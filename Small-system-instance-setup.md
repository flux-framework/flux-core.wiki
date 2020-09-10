## Background

This is a guide for setting a small (say 16 node) system instance
using flux-core 0.20.0.

This early release is stil fragile with respect to events that one would
expect to be "normal" on any cluster.  For example, crashing nodes.
However, it serves as a preview of how a Flux system instance works.

Also available is a [simpler guide][Single] for setting up a single node
system instance that works with earlier releases.

## Prerequisites

It is assumed that the MUNGE daemon is configured and operating, and
the same MUNGE key is used across the cluster.  MUNGE is used for signing
job requests.

It is assumed that UIDs of Flux users are synchronized across
the cluster.

A user named `flux` needs to be added, with a home directory for CURVE keys.
The `flux` UID must be the same across the cluster.
Systemd will launch the Flux broker as this user.

## Install flux-security and flux-core

Choose a prefix for installation.  These instructions assume a `--prefix` and other
`configure` arguments which would be typical for a "system" installation, e.g. as would
be set in an RPM or other distro package.

If you are starting from installed packages, these steps may be ignored.

Clone `flux-security`, build, and install to prefix:
```
$ ./autogen.sh
$ ./configure --prefix=/usr --sysconfdir=/etc --localstatedir=/var
$ make
$ make check
$ sudo make install
$ sudo ldconfig
```

Clone `flux-core`, apply PRs if necessary, build, and install to prefix:
```
$ ./autogen.sh
$ ./configure --prefix=/usr --sysconfdir=/etc --with-systemdsystemunitdir=/etc/systemd/system --localstatedir=/var --with-flux-security
$ make
$ make check
$ sudo make install
```

Ensure the `flux-imp` component from flux-security is installed setuid root. This is the one component of Flux that must run with privilege:
```
$ sudo chown root:root /usr/libexec/flux/flux-imp
$ sudo chmod 4755 /usr/libexec/flux/flux-imp
```

Replicate across all nodes.

## Generate CURVE keys

The system instance shares a CURVE public/private keypair that must
be distributed to all nodes.  At this time it must be stored in the
`flux` user's home directory:
```
$ sudo -u flux flux keygen
Saving /home/flux/.flux/curve/client
Saving /home/flux/.flux/curve/client_private
Saving /home/flux/.flux/curve/server
Saving /home/flux/.flux/curve/server_private
```
Do this on one node, then distribute the key to all other nodes
(if the `flux` home directory is not shared via a network file system).

## Edit config files

Create the following config files:

`/etc/flux/security/conf.d/sign.toml`
```toml
[sign]
max-ttl = 1209600  # 2 weeks
default-type = "munge"
allowed-types = [ "munge" ]
```

`/etc/flux/imp/conf.d/imp.toml`
```toml
[exec]
allowed-users = [ "flux" ]
allowed-shells = [ "/usr/libexec/flux/flux-shell" ]
```

`/etc/flux/system/conf.d/exec.toml`
```toml
[exec]
imp = "/usr/libexec/flux/flux-imp"
```

`/etc/flux/system/conf.d/access.toml`
```toml
[access]
allow-guest-user = true
allow-root-owner = true
```

Replicate across all nodes.

## Edit the bootstrap config file

This file is cluster specific, so substitute your hostnames and/or
network addresses.  The example is for a 16 node cluster named `fluke`
with hostnames of `fluke1` through `fluke16` and a management network
interface of `enp0s25`.

`/etc/flux/system/conf.d/bootstrap.toml`
```toml
[bootstrap]
default_port = 8050
default_bind = "tcp://enp0s25:%p"
default_connect = "tcp://%h:%p"

hosts = [
    { host = "fluke[1-16]" },
]
```

The file format more flexible than this example would indicate.
For more info, refer to the [man page][Bootstrap].

The first node in the hosts array, `fluke1` in this example, runs the
rank 0 broker, which hosts the majority of Flux's services.  To exclude
this node from running jobs create the following config:

`/etc/flux/system/conf.d/resource.toml`
```toml
[resource]
exclude = "0"
```

Replicate both files across all nodes.

## Content sqlite file

Flux is currently prolific in its use of disk space to back up
its key value store, proportional to the number of jobs run and the
quantity of standard I/O.  On your rank 0 node, ensure that the directory
for the `content.sqlite` file exists with plenty of space:

```
$ sudo mkdir -p /var/lib/flux
$ chown flux /var/lib/flux
$ chomd 700 /var/lib/flux
```

This space should be preserved across a reboot as it contains the
Flux job queue and record of past jobs.

## Systemd

Ensure that the systemd unit file launches the broker with the option
`--k-ary=N` where N is equal to the size of the instance.  (For now our
system instances will be small with flat tree-based overlay network).

Replicate this symlink and any modifications on all nodes.

## Starting Flux

You may now start flux with something like
```
$ sudo pdsh -w fluke[1-16] sudo systemctl start flux
```

Flux nodes can be started in any order or in parallel.

## Stopping flux

You can temporarily stop flux by running the following on the rank 0 node:
```
$ sudo systemctl stop flux
```
This kills any running jobs, but preserves the queue of jobs that have been
submitted but not yet allocated resources.

The other brokers on other nodes will shut down, then immediately respawn,
but they will not be online until the rank 0 broker is restarted.

## Draining a single node

To shut down a node, first drain it by rank (this is not yet automatic when
a node shuts down), then shut down the node e.g.
```
$ sudo flux resource drain 4
$ sudo flux resource list
     STATE NNODES   NCORES    NGPUS
      free     15       30        0
 allocated      0        0        0
      down      1        2        0
$ sudo rsh fluke5 systemctl stop flux
```

## Restoring a node to service

```
$ sudo rsh fluke5 systemctl start flux
$ sudo flux resource undrain 4
$ sudo flux resource list
     STATE NNODES   NCORES    NGPUS
      free     16       30        0
 allocated      0        0        0
      down      0        0        0
$
```

## Preventing new jobs from entering the queue

```
$ sudo flux queue disable System is shutting down
```

## Restoring queue access

```
$ sudo flux queue enable
```


[Single]: https://github.com/flux-framework/flux-core/wiki/Single-node-system-instance-setup

[Bootstrap]: https://flux-framework.readthedocs.io/projects/flux-core/en/latest/man5/flux-config-bootstrap.html

