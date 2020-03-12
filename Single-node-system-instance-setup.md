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

Create the following config files under `/usr/local/etc/flux`:

`security/conf.d/sign.toml`
```toml
[sign]
max-ttl = 1209600  # 2 weeks
default-type = "munge"
allowed-types = [ "munge" ]
```

`imp/conf.d/imp.toml`
```toml
[exec]
allowed-users = [ "flux" ]
allowed-shells = [ "/usr/local/libexec/flux/flux-shell" ]
```

`conf.d/exec.toml`
```toml
[exec]
imp = "/usr/local/libexec/flux/flux-imp"
```

## Set up flux user

Create an unprivileged "system" user named `flux`.  The flux broker will be run as this user by systemd.

## Embiggen the IMP! (if you dare)

```
$ chown root:root /usr/local/libexec/flux/flux-imp
$ chmod 4755 /usr/local/libexec/flux/flux-imp
```

