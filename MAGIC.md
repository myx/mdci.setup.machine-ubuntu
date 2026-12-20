# MAGIC.md — setup.machine-ubuntu

Maintainer notes for the Ubuntu OS floor. How the packages compose, and the `*` vs `**` rule, are in the repo-level `../MAGIC.md`. Users read `README.md`.

## This floor guards on `myx.common`, and the FreeBSD one does not

- `Requires:` names `standard/setup.feature-myx.common`, which bootstraps `myx.common` once before this floor. The guard stays for a host where `MYX_COMMON_SKIP_INSTALL` disables that step.
- `host/install/standard-ubuntu-machine.2.main.txt` opens by testing for the command and exiting with `ERROR: install myx.common first!` when it is absent. That is also the first point in this project where `myx.common` is touched at all, and it sits in the last declared step, so everything else in the floor has already run when it fires.
- `setup.machine-freebsd` carries no such guard and calls `myx.common` in its own first step. Both floors get `myx.common` from the same package; only the guard differs.

## This floor is the collection point for other projects' data directories

- Its `project.inf` declares seven `image-prepare:sync-source-files:**:data/<name>:<name>` pairs — `os-commands`, `trusted-ca`, `os-services-systemd`, `sudoers.d`, `cron.d`, `nftables.conf` and `netplan` — each with a matching `image-install:deploy-sync-files:` into `/usr/local/mdci-files/`.
- The `**` source selector collects those directories from every project in a host's dependency set, not only from this one.
- A project adding a `data/<one of those names>/` directory therefore needs no declaration to have it deployed on an Ubuntu host. Looking for a missing sync declaration in such a project is looking in the wrong place.
- `data/fluent-bit/` is not one of them: no project in this repo declares a sync for it.
- Kept on purpose: the files are unfinished, and the plan is to ship machine logs to mlog with them.

## The networking step is empty

- `host/install/standard-ubuntu-machine.1.networking.txt` is a shebang and a blank line.
- The real work is in the `.after.txt` counterpart, which syncs `netplan` and `nftables` and enables `nftables.service`. It does not restart nftables or apply netplan, since that may cut the connection to the server.

## `which -s` is BSD only

- The git-config block in `2.main` guards with `if which git > /dev/null; then`, the idiom this file already uses for its `myx.common` guard.
- `which -s git` is the BSD form. On Ubuntu it never passes, and inside an `if` it does not trip the fragment's own `set -ex`, so the `git config --system` settings would silently never apply.
- `setup.machine-freebsd` keeps `which -s`, which is valid there. Copying that block between the floors needs this change.

## Keepalive persists only where `/etc/sysctl.conf` exists

- `2.main.txt` sets the three TCP keepalive values with `myx.common lib/setSysctlConf`.
- That call applies the value, then persists it with `ReplaceLine` without `--create`. With no `/etc/sysctl.conf` the persist fails, `|| :` hides the failure, and the value is lost at reboot.
- A host where keepalive must survive a reboot is checked for `/etc/sysctl.conf` first.

## Renamed install fragments

Older entries here name fragments as they were then called.

- `standard-ubuntu-machine.2.main.txt` is now `standard-ubuntu-machine.2.{timezone,base-packages,motd,git}.txt`.
