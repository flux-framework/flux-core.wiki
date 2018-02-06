_DRAFT_

## Overview

The Flux key value store is an essential building block for Flux services.
This wiki page describes the current KVS design.

### Current design

As described in
[SRMPDS 2014 ](http://flux-framework.github.io/papers/Flux-SRMPDS-final.pdf),
the Flux KVS is a general purpose data store used by other Flux components.
It stores values under a hierarchical key space with a single leader
node and multiple caching followers. The weak consistency of its follower caches
has the following properties, using the taxonomy from
[Vogel 2007](http://www.allthingsdistributed.com/2007/12/eventually_consistent.html):
* _Causal consistency_: If process A communicates with process B that it
has updated a data item (passing a store version in that message),
a subsequent access by process B will return the updated value.
* _Read-your-writes consistency_: A process having updated a data item,
never accesses an older value.
* _Monotonic read consistency_: If a process has seen a particular value
for an object, any subsequent accesses will never return previous values.

These properties are achieved with hash trees and content-addressable storage,
borrowing ideas from
[ZFS](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.184.3704&rep=rep1&type=pdf),
[camlistore](https://camlistore.org/),
and [git](https://git-scm.com/book/en/v2/Git-Internals-Git-Objects).
KVS values and metadata are placed in a content-addressable store,
indexed by their hash digests, or "blobrefs".  The content store is described
in [RFC 10](https://github.com/flux-framework/rfc/blob/master/spec_10.adoc),
and briefly below.

KVS metadata consist of directories, symbolic links, and value references,
formatted as JSON objects.  These objects are described in
[RFC 11](https://github.com/flux-framework/rfc/blob/master/spec_11.adoc),
and briefly below.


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

It's actually slightly more complicated than that since large directories
and values can span multiple blobs.  Instead of always a single blobref,
directory entries contain a _dirref_ or _valref_ object that contain
arrays of blobrefs.  Following a _dirref_ to the next _dir_ object
may require fetching multiple blobs to reconstruct the next object.
Retrieving a value from a _valref_ may similarly require fetching multiple
blobs to reconstruct the final value.  Finally, as an optimization,
small values may be included directly in a directory entry in a _val_ object.

The basic KVS API for looking up a value by key is:
```C
flux_future_t *flux_kvs_lookup (flux_t *h, int flags, const char *key);
int flux_kvs_lookup_get (flux_future_t *f, const char **value);
```

The _future_ interface allows the RPC to be handed immediately, or to
be deferred to a continuation callback in a reactive program.  Other variants
are available for different forms of lookups, conveniently handling values
formatted as JSON objects, etc..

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

All updates are applied first on the leader node at the root of the TBON,
which then publishes a new root reference as a _setroot_ event.  Follwers keep
consistent with the leader by switching their root reference in response to
this event, so that all new look-ups begin at the new root directory.

Updates are transactional in that multiple changes can be batched up into
a single _commit_, which either succeeds or fails entirely, without making
intermediate states visible to users.

The basic KVS API for updating keys is:
```C
flux_kvs_txn_t *flux_kvs_txn_create (void);
int flux_kvs_txn_put_raw (flux_kvs_txn_t *txn, int flags,
                          const char *key, const void *data, int len);
flux_future_t *flux_kvs_commit (flux_t *h, int flags, flux_kvs_txn_t *txn);
void flux_kvs_txn_destroy (flux_kvs_txn_t *txn);
```

#### content cache

As mentioned above, a distinct distributed service, used by the KVS,
maps blobrefs to blobs, and implements a temporal cache on
each broker rank, backed ultimately by a sqlite database on rank 0.

When the KVS is performing a key look-up, tree objects are retrieved from
the content cache by blobref.  Blobs not present in the local
broker's content cache are faulted in from the TBON parent, recursing
up the tree until the request can be fulfilled.  Unused content cache
entries are expired from memory after a period of disuse.  They persist
in the sqlite database, which does not allow blobs to be deleted.

A store to the content cache is allowed to return once the entry is
present in the rank 0 memory cache, since this ensures it can be read
by any rank.  It must be written to sqlite before it can be expired
from the rank 0 memory cache.

The content store can be used independently, e.g. through the command line:
```
Usage: flux content load [OPTIONS] BLOBREF
   or: flux content store [OPTIONS]
```
or through the Flux api
```C
flux_future_t *flux_content_load (flux_t *h,
                                  const char *blobref, int flags);
int flux_content_load_get (flux_future_t *f, const void **buf, int *len);
flux_future_t *flux_content_store (flux_t *h,
                                   const void *buf, int len, int flags);
int flux_content_store_get (flux_future_t *f, const char **blobref);
```

#### namespaces

The KVS supports multiple namespaces.  The _primary namespace_ is
always available and can only be accessed by the instance owner.

The instance owner can create and destroy additional namespaces,
and assign each an _owner_ who can access the namespace, in addition
to the instance owner which can access all namespaces.
In Flux, each job is set up with its own namespace,
for the exclusive use of the job owner or _guest_.

Although commits are serialized on a given namespace, commits on
distinct namespaces can progress in parallel.

#### consistency

Flux event messages are sequenced and guaranteed to be delivered in order.
This property, and the serialization of commits on the leader node, ensure
that monotonic read consistency is achieved.

Read-your-writes consistency is obtained by piggy-backing the new root
blobref and sequence number normally received through a setroot event
on a commit response.  When the response from the leader node passes through
the local follower, the follower updates its root reference.  Thus, once a
commit response is received, the caller will always see that version of the
store or newer.  Races with the setroot event are avoided by versioning the
root blobrefs and ensuring root updates are never applied out of sequence.

Causal consistency is available programmtically.  After a commit, the root
blobref version can be read through an API call and passed to another rank,
which can make another API call to block until the follower root blobref
reaches that version, after which the data from the commit (or newer) can
be retrieved.

```C
/* Synchronization:
 * Process A commits data, then gets the store version V and sends it to B.
 * Process B waits for the store version to be >= V, then reads data.
 */
int kvs_get_version (flux_t *h, int *version);
int kvs_wait_version (flux_t *h, int version);
```

#### the secret other cache

In the current KVS implementation, there is a cache of content blobs
in the KVS module that sits in front of the content cache service.
Cached blobs are accessible directly rather than through RPC to the
local content cache service, except when there is a "fault",
and then access must be suspened while the RPC completes.  This local
cache is temporally expired like the content cache service.

When a request to look up a name is handled and a needed tree object
(for example a directory in the middle of a path) is not in cache, the
request message is queued on a cache entry that is waiting to be filled.
Once the cache entry has been filled, the request message queued on it is
"restarted" meaning handled like a new request.  Since all the tree objects
for the lookup up to that point should be in cache, it won't block until it
reaches the next missing tree object.  Multiple requests can be queued on
each cache entry, but only one content request is triggered regardless of
how many consumers there are for it.  This design was an optimization for
many requests looking up the same thing such as during a PMI exchange.

#### treeobj metadata format

##### Valref

A _valref_ refers to opaque data in the content store (the actual data,
not a _val_ object).

```json
{ "ver":1,
  "type":"valref",
  "data":["sha1-aaa...","sha1-bbb..."],
}
```

##### Val

A _val_ represents opaque data directly, base64-encoded.

```json
{ "ver":1,
  "type":"val",
  "data":"NDIyCg==",
}
```

##### Dirref

A _dirref_ refers to a _dir_ or _hdir_ object that was serialized and
stored in the content store.

```json
{ "ver":1,
  "type":"dirref",
  "data":["sha1-aaa...","sha1-bbb..."],
}
```

##### Dir

A _dir_ is a dictionary mapping keys to any of the tree object types.

```json
{ "ver":1,
  "type":"dir",
  "data":{
     "a":{"ver":1,"type":"dirref","data":["sha1-aaa"]},
     "b":{"ver":1,"type":"val","data":"NDIyCg=="},
     "c":{"ver":1,"type":"valref","data":["sha1-aaa","sha1-bbb"]},
     "d":{"ver":1,"type":"dir","data":{},
  }
}
```

##### Symlink

A _symlink_ is a symbolic pointer to a another KVS key, which may
or may not be fully qualified.

```json
{ "ver":1,
  "type":"symlink",
  "data":"a.aa",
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
