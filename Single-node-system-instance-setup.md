## Background

Although Flux is usually launched by another resource manager such as Slurm, or run standalone with the `flux start` command to do the work of one user, Flux was designed to run as a shared _system instance_.  Until recently, development was not complete on key components such as the IMP to permit Flux to run this way.

This page describes how to set up a Flux system instance on a single node.  The flux broker runs as a special non-root user named `flux`, and uses the setuid root IMP from the `flux-security` project to launch work as other users as requested.  Job requests are signed with MUNGE and authenticated by the IMP.

The broker is managed by systemd.  Flux's job history, the job queue, and other data are persistent across system reboots.  At this time, stopping Flux kills all running jobs.

DISCLAIMER:  This is a guide for early testing.  Besides being _very_ rough around the edges, this configuration has yet not undergone a rigorous security review, and thus is unsuitable for use outside of sandboxed test systems.

## Prerequisites

At the time of this writing, the following PR's have not yet been merged to flux-core.  You'll need these:

* job-exec: drop use of broker attrs, use conf file or cmdline instead #2821
* minimum support for multiuser job execution #2822
* job-ingest: ensure duplicate jobids are not issued across instance restart #2820

Also flux-security has work on the IMP kill subcommand pending that is needed for job cancellation to work.

## Install flux-security and flux-core

Choose a prefix for installation.  These instructions assume `/usr/local`, which is the default autoconf prefix.  If you prefer, you may set the prefix on the configure line with `--prefix`.

Clone `flux-security`, build, and install to prefix:
```
$ ./autogen.sh
$ ./configure
$ make
$ make check
$ sudo make install
$ sudo ldconfig
```

Clone `flux-core`, apply PR's if necessary, build, and install to prefix:
```
$ ./autogen.sh
$ ./configure --with-flux-security
$ make
$ make check
$ sudo make install DESTDIR=/
$ sudo ldconfig
```

## Edit config files

Create the following config files:

`/usr/local/etc/flux/security/conf.d/sign.toml`
```toml
[sign]
max-ttl = 1209600  # 2 weeks
default-type = "munge"
allowed-types = [ "munge" ]
```

`/usr/local/etc/flux/imp/conf.d/imp.toml`
```toml
[exec]
allowed-users = [ "flux" ]
allowed-shells = [ "/usr/local/libexec/flux/flux-shell" ]
```

`/usr/loal/etc/flux/conf.d/exec.toml`
```toml
[exec]
imp = "/usr/local/libexec/flux/flux-imp"
```

## Set up flux user

Create an unprivileged "system" user named `flux`.  The flux broker will be run as this user by systemd.

## Bring out the IMP!

```
$ chown root:root /usr/local/libexec/flux/flux-imp
$ chmod 4755 /usr/local/libexec/flux/flux-imp
```

## Content sqlite file

Systemd arranges to put the `content.sqlite` file in `/usr/local/var/lib/flux`.  The directory is created automatically if it doesn't exist, by the systemd unit file.  Be aware that flux will make use of significant disk space in this location, proportional to the number of jobs run through the system.

The content.sqlite file is essentially a log that contains all the data that has ever been stored in the Flux KVS.   Tools for shrinking it are planned but do not yet exist.  Currently the only safe way to clean up is to copy all the data you need out of the Flux KVS, stop Flux, and remove the file.  When Flux is started again, it will start from scratch with no history.

## Systemd

Ensure that the Flux systemd unit file is known to systemd:
```
$ sudo ln -s /usr/local/lib/systemd/system/flux.service /etc/systemd/system/flux.service
```
You may now start flux with
```
$ sudo systemctl flux start
```
View the broker logs with
```
$ sudo journalctl -u flux
```
(The left and right arrow keys let you see text that is past the margin, like `less(1)`)

Stop or restart Flux with
```
$ sudo systemctl stop flux
$ sudo systemctl restart flux
```

## Try it out
```
$ flux mini run id
$ flux jobs -a -A
```

To do anything as instance owner, prefix it with `sudo -u flux...`
