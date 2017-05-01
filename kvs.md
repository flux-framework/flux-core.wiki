_DRAFT_

## Overview

The Flux key value store is an essential building block for Flux services.
This wiki page describes the current KVS design, and some changes
needed to improve performance and support users sharing a Flux instance.

### Current design

As we described in
[SRMPDS 2014 ](http://flux-framework.github.io/papers/Flux-SRMPDS-final.pdf),
the Flux KVS is a general purpose data store used by other Flux components.
It stores JSON values under a hierarchical key space with a single master
node and multiple caching slaves. The weak consistency of our slave caches
has the following properties, using the taxonomy from
[Vogel 2007](http://www.allthingsdistributed.com/2007/12/eventually_consistent.html):
* _Causal consistency_: If process A communicates with process B that it
has updated a data item (passing a store version in that message),
a subsequent access by process B will return the updated value.
* _Read-your-writes consistency_: A process having updated a data item,
never accesses an older value.
* _Monotonic read consistency_: If a process has seen a particular value
for an object, any subsequent accesses will never return previous values.

We achieve these properties with hash trees and content-addressable storage,
borrowing ideas from
[ZFS](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.184.3704&rep=rep1&type=pdf),
[camlistore](https://camlistore.org/),
and [git](https://git-scm.com/book/en/v2/Git-Internals-Git-Objects).
Serialized JSON objects are placed in a content-addressable object store,
indexed by their hash digests.  We refer to the hash digests as "blobrefs",
borrowing the term from camlistore.  The objects consist of directories
(metadata objects that map a list of names to blobrefs) and values (data).

#### key look-up

Path components of a key each reference a directory entry in a different
directory.  The first path component is looked up by following a root
blobref to the root directory, finding a matching entry, and following
that blobref to a new entry, and so on until the terminal name is reached
and the resulting object is returned to the user.

For example, if the root blobref is `sha1-1c002dde` and we have stored
`a.b.c = 42`, we would look it up as follows:
1) load root directory from `sha1-1c002dde`, find `a` is at `sha1-3f2243ef`
2) load `a` from `sha1-3f2243ef`, find `b` is at `sha1-023e9b2d`
3) load `b` from `sha1-023e9b2d`, find `c` is at `sha1-7ff234a8`
4) load `c` from `sha1-7ff234a8`, and return the object: `42`.

The basic KVS API for looking up keys is:
```C
int kvs_get (flux_t *h, const char *key, char **json_str);

```

#### key update

An important property of the hash tree structure is that any update
results in a new root blobref .  Continuing the example,
to update `a.b.c = 43`, we:
1) store the object `43` to `sha1-62302aff`
2) update `b` to associate `c` with `sha1-62302aff`, and
store `b` to `sha1-8fe9b2c3
3) update `a` to associate `b` with `sha1-8fe9b2c3`, and
store `a` to `sha1-aacc76b4`
4) update root to associate `a` with `sha1-aacc76b4`, and
store root to `sha1-033fbe92`
5) the new root blobref is `sha1-033fbe92`.

All updates are applied first on the master node at the root of the TBON,
which then publishes a new root reference as a _setroot_ event.  Slaves keep
consistent with the master by switching their root reference in response to
this event, so that all new look-ups begin at the new root directory.

The basic KVS API for updating keys is:
```C
int kvs_put (flux_t *h, const char *key, const char *json_str);
int kvs_commit (flux_t *h, int flags);
int kvs_fence (flux_t *h, const char *name, int nprocs, int flags);

```

#### content cache

A distinct distributed service, used by the kvs, maps blobrefs to
blobs (objects), and implements a temporal cache on each broker rank,
backed ultimately by a sqlite database on rank 0.  The content cache
is described in
[RFC 10](https://github.com/flux-framework/rfc/blob/master/spec_10.adoc)

When the kvs is performing a key look-up, objects are retrieved from
the content cache by blobref.  Objects not present in the local
broker's content cache are faulted in from the TBON parent, recursing
up the tree until the request can be fulfilled.  Unused content cache
entries are expired from memory after a period of disuse.  They persist
in the sqlite database, which does not allow objects to be deleted.

A store to the content cache is allowed to return once the entry is
present in the rank 0 memory cache, since this ensures it can be read
by any rank.  It must be written to sqlite before it can be expired
from the rank 0 memory cache.

The content store can used independently, e.g. through the command line:
```
Usage: flux content dropcache [OPTIONS]
   or: flux content flush [OPTIONS]
   or: flux content load [OPTIONS] BLOBREF
   or: flux content spam N [M]
   or: flux content store [OPTIONS]
Access content store
  -h, --help             Display this message.
```
or through the Flux api
```C
flux_rpc_t *flux_content_load (flux_t *h, const char *blobref, int flags);
int flux_content_load_get (flux_rpc_t *rpc, void *buf, int *len);

flux_rpc_t *flux_content_store (flux_t *h, const void *buf, int len, int flags);
int flux_content_store_get (flux_rpc_t *rpc, const char **blobref);
```

#### consistency

The Flux overlay network guarantees ordered delivery, which gives us
monotonic read consistency for free, since setroot events will be received
on slaves in the same order they were processed.

We achieve read-your-writes consistency by routing commit requests through
the KVS slave, and by piggy-backing the new root blobref and sequence number
on a commit response.  As the response passes through the slave, the
the slave's root blobref is updated before the response is returned to
the caller.  We avoid racing with the setroot event here, and potentially
breaking monotonic read consistency, by versioning the root blobrefs and
ensuring root updates are never applied out of sequence.

We achieve causal consistency by allowing this version number to be read
after a commit, and by providing another call to wait for this root version
or greater on another rank before accessing the value.

```C
/* Synchronization:
 * Process A commits data, then gets the store version V and sends it to B.
 * Process B waits for the store version to be >= V, then reads data.
 */
int kvs_get_version (flux_t *h, int *version);
int kvs_wait_version (flux_t *h, int version);
```

#### the secret other cache

In the current KVS implementation, there is a cache of content objects
in the KVS module.  This used to be the main content cache before the
content cache was added as a separate service.  Now with the content
cache, this cache merely sits in front of the content cache service on
the local broker rank.  Objects in the local cache are stored as json
objects (as opposed to "serialized as blob" form returned by the content
cache.  They are accessible directly rather than through a message RTT
to the local content cache service, except when there is a "fault", and
then access must wait on an RPC to the content cache.  This local cache
is temporally expired like the content cache.

When a request to look up a name is handled and a needed object (for example
a directory in the middle of a path) is not in cache, the request message
is queued on a cache entry that is waiting to be filled.  Once the object
has been filled, the request message queued on it is "restarted" meaning
handled like a new request.  Since all the objects up to that point should
be in cache, it won't block until it reaches the next missing object.
Multiple requests can be queued on each object, but for each cache entry
only one content request is triggered regardless of how many consumers
there are for it.  This design was an optimization for many requests looking
up the same thing such as during a PMI exchange.

#### legacy metadata format

Directories are a dictionary of names to directory entries.

Directory entries are typed:
* FILEREF - reference to value
* FILEVAL - the value itself
* DIRREF - reference to directory
* DIRVAL - the directory itself
* LINKVAL - a "symbolic link"

The fact that directories and files can represented by value or by
reference has two implications:
1) As an optimization, "small" values can be directly represented,
avoiding the overhead of indirection
2) An entire namespace can be "rolled up" into a parent directory.
This is used during commit processing.

Example: consider KVS containing:
```
a="foo"
b="bar"
c.d="baz"
X -> c.d
```
Root directory:
```json
{
    "a": {"FILEREF": "sha1-f1d2d2f924e986ac86fdf7b36c94bcdf32beec15"},
    "b": {"FILEREF": "sha1-8714e0ef31edb00e33683f575274379955b3526c"},
    "c": {"DIRREF": "sha1-6eadd3a778e410597c85d74c287a57ad66071a45"},
    "X": {"LINKVAL": "c.d"}
}
```

Deep copy of root directory:
```json
{
    "a": {"FILEVAL": "foo"},
    "b": {"FILEVAL": "bar"},
    "c": {"DIRVAL": {"d": {"FILEVAL": "baz"}}},
    "X": {"LINKVAL": "c.d"}
}
```

#### watch

Any key (including the root directory) can be "watched", such that a user
receives callbacks for each key change.

The implementation of "watch" is identical to "get" except that state is
kept in the local KVS module after a response is sent.  Each time a setroot
event is received indicating that the KVS has a new root, any pending
watch requests are run.  Running consists of walking from the new
root to the watched key, retrieving the value, and comparing it to the
old value.  This continues until the client disconnects (generating a
kvs.disconnect request), or an unwatch request is received.

Because all watched keys have to be looked up from the root on
_every_ KVS commit, watching a key has a high overhead.

```C
typedef int (*kvs_set_f)(const char *key, const char *json_str, void *arg,
                         int errnum);
int kvs_watch (flux_t *h, const char *key, kvs_set_f set, void *arg);
```

#### optimization: piggyback root directory on setroot event

The KVS design calls for publication of a setroot event each time
the root blobref changes.

Since most lookups will need to start with the root directory
(the object pointed to by the root blobref), the new root directory will
most likely not be in cache, and any watched keys will be looked up on
every commit, the root directory object is made part of the setroot event
so this lookup is avoided.

#### optimization: commit merging

Since all updates are serialized through the rank 0 commit process,
this area of the code is an obvious target for optimization.
One such optimzation is commit merging.

_commit merging_ is implemented by queuing parsed commit requests
during the main part of the reactor loop, and processing them only
when the reactor has no events (request messages) pending, using
the prepare/check/idle watcher pattern.

This minimizes the work that is duplicated for each commit:  creating
a temporary in-memory json object to work on, and updating the root
reference and top level directories when the commit is finalized.
This saves time, but also reduces the number of intermediate objects
writen to the content cache.

A problem arises when intermediate values for a key are overwritten
in merged commits, and a "watcher" needs to see each value to function
properly, such as to synchronize a state machine.  To solve this,
a `KVS_NO_MERGE` flag may be added to `kvs_commit()`, which indicates
that the merge should not be subject to this optimization.

### Rework

#### treeobj

[RFC 11](https://github.com/flux-framework/rfc/blob/master/spec_11.adoc)
is an attempt to address shortcomings of the legacy metadata format:

* append to value without re-copying the whole thing to new content object,
or hacks like libkz which uses sequenced keys in a directory to represent a
stream of data.
* represent values larger than max content blob size, since limiting blob
size reduces head of line blocking by oversize messages
* ability to create a namespace directly in the content store "offline" then
link it in the KVS in one go, e.g. with `kvs_put_treeobj()`.
* improve scalability of large directories with "hdir", e.g. to avoid the need
for the "deep lwj" workaround.


