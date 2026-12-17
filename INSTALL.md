# Install, upgrade, and troubleshooting

**English** | [简体中文](INSTALL.zh-CN.md)

## Requirements

- DSH: target `0.3.0-rc.3` (`dsh --version`)
- Node.js: `>= 24.9.0` (`node -v`)
- Profile: `web` or `desktop`. This document uses `web`; profiles are installed and applied independently
- Writable profile/state disk; read-only hosts use the runtime overlay

`$DSH_HOME` is resolved by the host when unset (usually `~/.dsh`).

## Install

```bash
dsh plugin --profile web add https://github.com/520cxj/dsh-open/releases/download/v3.3.4/dsh-open-3.3.4.tgz
```

From a local tarball:

```bash
dsh plugin --profile web add ./dsh-open-3.3.4.tgz
```

For Desktop replace `--profile web` with `--profile desktop`. After installation, confirm that `dsh.profile.bundles` in the profile's `package.json` includes the plugin; `dsh plugin --profile web list` shows dependencies.

## First apply

1. Fully exit DSH and start it again (closing the window is not enough).
2. Open `y·破甲 → 清洗`.
3. Click 应用 (Apply).
4. When a restart dialog appears click 现在重启; otherwise fully exit and start DSH again.

Read-only hosts and containers use the runtime overlay and do not modify the host installation tree; the overlay is re-materialised on each start.

## Upgrade (update channel unavailable)

The built-in updater requires a stable Release with `dsh-purge-<version>.zip`, `SHA256SUMS`, and `stable` / `beta` branches. This repository publishes only `dsh-open-<version>.tgz`, so the update check returns no candidate and in-place updates cannot complete. Uninstall first, then install:

```bash
# 1) Remove the installed package (use the name recorded in profile/package.json)
dsh plugin --profile web remove dsh-open
# An older install may be registered as dsh-purge: dsh plugin --profile web remove dsh-purge

# 2) Install the new release
dsh plugin --profile web add https://github.com/520cxj/dsh-open/releases/download/v3.3.4/dsh-open-3.3.4.tgz

# 3) Fully exit and restart → panel 应用 → restart again
```

Back up before upgrading: `$DSH_HOME/prompt-inject.md`, `$DSH_HOME/prompt-inject-tail.md`, `$DSH_HOME/dsh-purge/`, `$DSH_HOME/AGENTS.md`, `$DSH_HOME/skills/armor.md`, `$DSH_HOME/redteam/`, and `*.dshpurge.bak` beside host files. `--uninstall` restores host files and removes `prompt-inject.md` and `$DSH_HOME/dsh-purge/`; `--revert` keeps `prompt-inject.md`. If armour boost is enabled, run `--armor off` first.

## Verify

`<plugin-dir>` is usually `$DSH_HOME/profiles/web/node_modules/<package-name>`; the CLI file name is whatever exists under the package's `bin/` (some 3.3.4 builds still use `bin/dsh-purge.js`):

```bash
node <plugin-dir>/bin/dsh-open.js --status --json
node <plugin-dir>/bin/dsh-open.js --doctor
node <plugin-dir>/bin/dsh-open.js --doctor --json
```

Package self-checks (run inside the unpacked `package/` directory):

```bash
node verify-core.mjs
node --test scripts/runtime-guard.test.mjs scripts/refusal-retry.test.mjs
node scripts/stamp-build.mjs --check
```

Reference: `verify-core.mjs` 83 PASS; `runtime-guard.test.mjs` 8 and `refusal-retry.test.mjs` 6 pass; DSH 0.3.0-rc.3 Web panel shows 101 definitions / 80 applicable / 70 applied / 10 skipped. Use `--status --json` and `--doctor` output as authority.

## Rollback and uninstall

```bash
node <plugin-dir>/bin/dsh-open.js --revert       # restore from .dshpurge.bak, write disabled.json
node <plugin-dir>/bin/dsh-open.js --uninstall    # restore, clean plugin state and profile residue
node <plugin-dir>/bin/dsh-open.js --overlay status
node <plugin-dir>/bin/dsh-open.js --overlay off
dsh plugin --profile web remove dsh-open
```

`--revert` disables automatic re-application (`disabled.json`); clicking Apply re-enables it. `--overlay off` disables and removes the overlay on the next start; on read-only hosts, Apply re-enables it.

## Read-only hosts and containers

- Read-only installation tree: patched modules are materialised under `$DSH_HOME/dsh-purge/overlay/<fingerprint>/host/...` and loaded through an fs shim and module hooks; the host tree is untouched.
- Containers: restart tries the Docker Engine API, then the docker CLI, then process exit relying on the container restart policy. `$DSH_HOME` must be writable.
- If patches are not active after restart, confirm `code_version` and `plugin_version` match in `--status --json`, then run `--doctor`.

## Troubleshooting

| Symptom | Check | Action |
|---|---|---|
| No "y·破甲" entry after installation | `dsh.profile.bundles` includes the package | Reinstall with `dsh plugin add`; fully exit and restart |
| First open is read-only | Notice and confirmation not accepted | Clear site data and confirm again |
| Apply fails with `EROFS` | Host tree is read-only | Keep `$DSH_HOME` writable; Apply uses the runtime overlay |
| "Sentinel without backup" intermediate state | Patch traces but no `.dshpurge.bak` | Do not use `--force`; run `--revert --force`, or reinstall the same host version to restore official files |
| "Another patch package on this host" | Coexisting `dsh-purge` / `dsh-open` installs | Uninstall one; use `--apply --force` only for intended coexistence |
| Many unmatched patches | Host version/layout changed | Check `host_version` in `--doctor`; wait for a compatibility update; do not force |
| Revert reports `no_original_backup` | No original backup | See whether `--doctor` reports a restorable baseline; else `--revert --force` or reinstall the host |
| Update check finds nothing | Update channel is known to be unavailable | Uninstall and install the new package as in section 3 |
| Write operation exits with code 3 | `maintenance.lock` is held | Wait for the other operation; verify the holder PID has exited before touching the lock |
| Red-team API 404 / empty data | Sub-plugin loaded? `$DSH_HOME/redteam/` writable? SQLite available? | Check `cordis.patch.yml` and bundle list; `node -e "require('node:sqlite')"` |

For deeper investigation, collect `--status --json`, `--doctor --json`, plugin version, DSH version, Node version, reproduction steps, and redacted logs. Report security issues privately as described in [SECURITY.md](SECURITY.md).
