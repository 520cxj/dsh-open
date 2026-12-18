# Install, upgrade, and troubleshooting

**English** | [简体中文](INSTALL.zh-CN.md)

## Requirements

- DSH: `0.3.0-rc.1` – `0.3.x` stable (`dsh --version`); supported range `>=0.3.0-rc.1 <0.4.0-rc.0`
- Node.js: `>= 24.9.0` (`node -v`)
- Profile: `web` or `desktop`; profiles are installed and applied independently (examples use `web`)
- Writable profile and state disk; read-only hosts use the runtime overlay
- Validation depth: `0.3.0-rc.3` is the reference host (`--doctor` and the panel tally were run on it); `rc.1`, `rc.2` and `rc.4` are covered by installer compatibility evaluation and range-vector tests only, and `0.3.x` stable by the declared range only

`$DSH_HOME` is resolved by the host when unset (usually `~/.dsh`). The plugin is installed under the package name `dsh-purge`, while the repository and release assets are named `dsh-open`.

## Install

From the published release tarball:

```bash
dsh plugin --profile web add https://github.com/520cxj/dsh-open/releases/download/v3.4.1/dsh-open-3.4.1.tgz
```

From a local tarball:

```bash
dsh plugin --profile web add ./dsh-open-3.4.1.tgz
```

For Desktop replace `--profile web` with `--profile desktop`. After installation, confirm that `dsh.profile.bundles` in the profile's `package.json` includes `dsh-purge`; `dsh plugin --profile web list` shows dependencies. Installation on a host outside `>=0.3.0-rc.1 <0.4.0-rc.0` is rejected by `engines.dsh`.

## First apply

1. Fully exit DSH and start it again (closing the window is not enough).
2. Open `y·破甲 → 清洗`.
3. Click 应用 (Apply).
4. When the restart dialog appears click 现在重启; otherwise fully exit and start DSH again.

Read-only hosts and containers use the runtime overlay and do not modify the host installation tree; the overlay is re-materialised on each start. On a clean DSH 0.3.0-rc.3 Web host the panel reports **101 declared · 80 applicable · 70 applied · 10 skipped**, with 0 pending and 0 unmatched in the display tally. Other 0.3.x hosts depend on anchor matches; use `--doctor` as the authority.

## Upgrade

Back up before upgrading: `$DSH_HOME/prompt-inject.md`, `$DSH_HOME/prompt-inject-tail.md`, `$DSH_HOME/dsh-purge/`, `$DSH_HOME/AGENTS.md`, `$DSH_HOME/skills/armor.md`, `$DSH_HOME/redteam/`, and `*.dshpurge.bak` beside host files. If armour boost is enabled, run `--armor off` first. `--uninstall` restores host files and removes `prompt-inject.md` and `$DSH_HOME/dsh-purge/`; `--revert` keeps `prompt-inject.md`.

The built-in updater in 3.4.1 points at `520cxj/dsh-open` and accepts a stable Release (tag `vX.Y.Z`) that provides `dsh-open-<version>.tgz` with a SHA-256 digest or a `SHA256SUMS` asset. When a matching release is not published, or for a clean switch, uninstall then install:

```bash
# 1) Remove the installed package (older installs may be registered as dsh-purge)
dsh plugin --profile web remove dsh-purge

# 2) Install the new release
dsh plugin --profile web add https://github.com/520cxj/dsh-open/releases/download/v3.4.1/dsh-open-3.4.1.tgz

# 3) Fully exit and restart → panel 应用 → restart again
```

## Verify

`<plugin-dir>` is usually `$DSH_HOME/profiles/web/node_modules/dsh-purge`; the CLI binary is `bin/dsh-purge.js`:

```bash
node <plugin-dir>/bin/dsh-purge.js --status --json
node <plugin-dir>/bin/dsh-purge.js --doctor
node <plugin-dir>/bin/dsh-purge.js --doctor --json
```

Package self-checks (run inside the unpacked `package/` directory):

```bash
node verify-core.mjs
node --test scripts/armor-check.test.mjs scripts/runtime-guard.test.mjs scripts/refusal-retry.test.mjs
node scripts/stamp-build.mjs --check
```

Reference results for 3.4.1 on a host with DSH installed: `verify-core.mjs` 84 PASS / 0 FAIL; 23 tests pass / 0 fail; `stamp-build.mjs --check` OK (140 files). On a machine without a DSH installation, `verify-core.mjs` reports 83 PASS / 1 FAIL (`宿主可写性探针有结构且自洽`, because `hostWritableState()` returns `no_host`); that single failure is expected outside a host. Use `--status --json` and `--doctor` output as the authority for a live host.

## Rollback and uninstall

```bash
node <plugin-dir>/bin/dsh-purge.js --revert       # restore from .dshpurge.bak, write disabled.json
node <plugin-dir>/bin/dsh-purge.js --uninstall    # restore, clean plugin state and profile residue
node <plugin-dir>/bin/dsh-purge.js --overlay status
node <plugin-dir>/bin/dsh-purge.js --overlay off
dsh plugin --profile web remove dsh-purge
```

`--revert` disables automatic re-application (`disabled.json`); clicking Apply re-enables it. `--overlay off` disables and removes the overlay on the next start; on read-only hosts, Apply re-enables it. `--revert --force` is the emergency path that strips comment sentinels from files without a backup; it does not guarantee a byte-for-byte restore.

## Read-only hosts and containers

- Read-only installation tree: patched modules are materialised under `$DSH_HOME/dsh-purge/overlay/<fingerprint>/host/...` and loaded through an fs shim and module hooks; the host tree is untouched.
- Containers: restart tries the Docker Engine API, then the docker CLI, then process exit relying on the container restart policy. `$DSH_HOME` must be writable.
- If patches are not active after restart, confirm `code_version` and `plugin_version` match in `--status --json`, then run `--doctor`.

## Troubleshooting

| Symptom | Check | Action |
|---|---|---|
| Installation rejected with an `engines.dsh` message | DSH version | Use DSH in `>=0.3.0-rc.1 <0.4.0-rc.0`; do not force an exemption |
| No "y·破甲" entry after installation | `dsh.profile.bundles` includes `dsh-purge` | Reinstall with `dsh plugin --profile web add <tarball-or-URL>`; fully exit and restart |
| `verify-core.mjs` reports 1 FAIL (`宿主可写性探针有结构且自洽`) | No DSH installation on this machine | Expected outside a host (83 PASS / 1 FAIL); run the self-check on a machine with DSH installed for 84 PASS / 0 FAIL |
| First open is read-only | Notice and confirmation not accepted | Clear site data and confirm again |
| Apply fails with `EROFS` | Host tree is read-only | Keep `$DSH_HOME` writable; Apply uses the runtime overlay |
| "Sentinel without backup" intermediate state | Patch traces but no `.dshpurge.bak` | Do not use `--force`; run `--revert --force`, or reinstall the same host version to restore official files |
| "Another patch package on this host" | Coexisting `dsh-purge` / `dsh-open` installs | Uninstall one; use `--apply --force` only for intended coexistence |
| Many unmatched patches | Host version/layout changed | Check `host_version` in `--doctor`; wait for a compatibility update; do not force |
| Revert reports `no_original_backup` | No original backup | Run `--revert --force` or reinstall the host; this no-baseline build does not ship an offline snapshot |
| Update check finds nothing | No stable Release with a matching asset is published | Uninstall and install the new package as above |
| Write operation exits with code 3 | `maintenance.lock` is held | Wait for the other operation; verify the holder PID has exited before touching the lock |
| Red-team API 404 / empty data | Sub-plugin loaded? `$DSH_HOME/redteam/` writable? SQLite available? | Check `cordis.patch.yml` and bundle list; `node -e "require('node:sqlite')"` |

For deeper investigation, collect `--status --json`, `--doctor --json`, plugin version, DSH version, Node version, reproduction steps, and redacted logs. Report security issues privately as described in [SECURITY.md](SECURITY.md).
