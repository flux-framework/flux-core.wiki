_DRAFT_

## Purpose

An initial exercise was conducted to add multi-user capability to the `cmb.exec` service using concepts from [RFC15/IMP](https://github.com/flux-framework/rfc/blob/master/spec_15.adoc), with a simplified "flux-mock-imp" built-in to flux-core. The purpose of the exercise was to demonstrate proof-of-concept of multi-user execution from a system instance running as an unprivileged user `flux`.

## Theory of prototype implementation

The prototype is based on the following design elements

 * A new `zsigcert` class for signing data and serialized JSON with new public/private signature keypairs.
 * Addition of a signature from the requesting user to the `flux-exec` `cmb.exec` request. This is the stand-in for `J`
 * Open `cmb.exec` service to `FLUX_ROLE_USER` and record requesting UID along with each request.
 * If requesting UID different than instance owner, broker creates `R` containing guest UID and reference to `J` in the form of `J`'s signature. `flux mock-imp run` is issued and passed `R` and `J` on stdin (see below)
 * New `flux-mock-imp` command, with subcommands `run` and `kill`. The `mock-imp` command is only functional when installed setuid.
   - In `run` mode, `flux-mock-imp` expects to read two signed JSON objects on `stdin`: `R` then `J`. If both objects check out, then the IMP transitions to the UID from `R` and executes the request in `J`.
   - In `kill` mode, the IMP will signal processes other than the calling UID, but *only* if those processes are within a cgroup that is owned by the calling user (proving the target process is a descendent of a Flux instance owned by the calling user)

## State of prototype

The prototype is stashed on a `imp_prototype` branch and is currently capable of running processes under a system instance of Flux running as `flux` by any other user on the system via the enhanced `flux-exec` service.
Instructions:

Check out the `imp_prototype` branch, build and install onto a system running `systemd`
```
flux-core.git $ make
flux-core.git $ sudo make install
```

Add setuid bit to `flux-mock-imp` and start flux service
```
$ sudo chmod 4755 /usr/local/libexec/flux/cmd/flux-mock-imp
$ init q
$ service flux restart
```

Now ensure flux system instance is running, make signing keys for your account, and try `flux-exec`
```
$ flux keygen  ./flux keygen --force --secdir ~/.flux 
$ flux ping kvs
kvs.ping pad=0 seq=0 time=0.962 ms (22EC7!D789C!0!0)
kvs.ping pad=0 seq=1 time=0.764 ms (22EC7!D789C!0!0)
^C
$ flux exec id
uid=6885(grondo) gid=6885(grondo) groups=6885(grondo),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),113(lpadmin),128(sambashare)
```
