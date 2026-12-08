# Getting started with RustyRig Remote

RustyRig provides networked amateur-radio station control, audio, chat and resource access. Native GTK and terminal clients and rrserver are actively developed. Begin on a controlled LAN or VPN; this is testing software, not a security or RF safety certification. Use matching client, server and library builds.

## Install on Debian or Devuan

The packaging toolkit is [rrpk](https://github.com/PripyatAutomations/rrpk), maintained on **master**. The public root entry points delegate to the distribution-specific package manager.

```sh
git clone --branch master https://github.com/PripyatAutomations/rrpk.git
cd rrpk
./install-deps.sh
./reinstall.sh --all
```

On a server-only host, use `./reinstall.sh --with-server`; on a client-only host, use `./reinstall.sh --with-client`. On a host running both, use `--all`. The lower-level Debian builder is `packaging/build-debs.sh`, not a root-level script. Consult [rrpk's package scope documentation](https://github.com/PripyatAutomations/rrpk/blob/master/doc/PACKAGE-SCOPES.md) for details. Arch and Fedora dependency-install paths exist, but package reinstall/removal on those platforms are not implemented in the current dispatcher.

These instructions are checked against the current packaging entry points, not a fresh installation performed during this migration. Check the build output before proceeding. Keep the packages at compatible revisions and back up station configuration and databases before upgrades.

## First connection

Configure and start rrserver using your distribution's service manager. A systemd procedure is not a Devuan/SysVinit procedure. The service account must have access to the server's audio and CAT devices. Create or use the authorized administrator account; do not assume a universal default administrator password. Connect the native client to the server with appropriate TLS trust and an authorized account.

The current wire schema uses **rustyrig.v2**; version 1 peers are incompatible. Read [protocol compatibility](../reference/protocol/wire-v2.md) before mixing builds. Browser WebUI v2 interoperability is not verified.

Start with receive-only operation. Check CAT readback and RX audio before configuring or testing TX. Never bypass PTT interlocks.

## Next chapters

- [Operate and listen](02-operating.md)
- [First script and UI API](03-scripting.md)
- [Verification and limitations](../verification.md)

The detailed server configuration wizard and hardware installation walkthrough remain in the source repository pending fresh-server GTK validation; they are not certified current handbook procedures.
