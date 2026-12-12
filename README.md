# setup.machine-ubuntu

The Ubuntu OS floor. It sets base packages, timezone, TCP keepalive and git settings, and the file contracts that other packages fill: os-commands, systemd services, sudoers, cron, trusted CAs, netplan and nftables.

Maintainer notes: `MAGIC.md`. How the packages compose: `../MAGIC.md`.

## Requires

- `standard/setup.feature-myx.common` (`setup.feature-myx.common`), which installs `myx.common` once before this floor runs. `MYX_COMMON_SKIP_INSTALL` disables that step, and then `2.main` stops with `ERROR: install myx.common first!` when `myx.common` is missing.
- Runs as root.

## What it installs and configures

Steps, in order (`host/install/standard-ubuntu-machine.*.txt`):

- `0.prepare` — creates `MDCI_FILES_PATH`.
- `1.*` contracts — each one syncs `/usr/local/mdci-files/<name>` to its system place:

  | contract | lands in |
  |---|---|
  | `os-commands` | `/usr/local/sbin/` |
  | `trusted-ca` | `*-*-root-ca.crt` to `/usr/local/share/ca-certificates/`, then `update-ca-certificates` |
  | `os-services-systemd` | `/usr/local/lib/systemd/system/` (with `--delete`); each `*.service` is enabled, and a same-named copy in `/etc/systemd/system/` is removed |
  | `sudoers.d` | `/etc/sudoers.d/` |
  | `cron.d` | `/etc/cron.d/` |

- `2.main` — timezone UTC; removes `motd-news-config`, `modemmanager`, `unattended-upgrades`; installs base tools with apt (`curl`, `wget`, `jq`, `git`, `fzf`, `smartmontools` and others); `myx.common install/updates` and `setup/server`; TCP keepalive tuning; disables dynamic motd; system git timeouts.
- `1.networking.after` — runs after the main step:
  - `netplan/` to `/etc/netplan/`;
  - `nftables.conf/nftables.conf` to `/etc/nftables.conf`, and enables `nftables.service`.
  - It does not restart nftables or apply netplan. Do that by hand, since it may cut the connection.

Any package can add files to a contract: put them in its own `data/<contract>/`. The floor collects them with `**`.

## Inputs

| variable | default | effect |
|---|---|---|
| `MDCI_FILES_PATH` | `/usr/local/mdci-files` (defined here) | staging directory for synced files |
| `MDCI_USER` | — | when set, owns `MDCI_FILES_PATH` |

## Commands

From the workspace:

- `actions/os/uname-ubuntu.sh [keyword]` — prints release, kernel and arch for every host with the `ubuntu` keyword.

## Recipes

- `recipes/Ubuntu-PrepareEmptyOS.md` — first steps on a fresh install, before the first deploy.
