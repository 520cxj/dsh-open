# Install, Upgrade and Troubleshooting

Applies to dsh-open **v3.5.6** (package name `dsh-purge`).

## 1. Requirements

- DSH: `0.3.0-rc.1` – `0.3.x` stable (`engines.dsh`: `>=0.3.0-rc.1 <0.4.0-rc.0`)
- Node.js: `>= 24.9.0` (the host and plugin entry points use `import.meta.main` and `node:sqlite`; on Node 22 the host exits 0 with no output instead of starting — do not downgrade)
- Profile: `web` or `desktop` (installed and applied separately; `web` used below). Desktop-only patches and Windows paths are not verified in this build — see "Known limitations" in README
- The profile and state directory must be writable; read-only hosts use the runtime overlay
- Reference host `0.3.0-rc.3`; `rc.1`, `rc.2`, `rc.4` have installer compatibility checks and clean-sample anchor audits; 0.3.x stable is covered by the version range

`$DSH_HOME` defaults to the host's resolution (usually `~/.dsh`). The package is installed as `dsh-purge`; the repository and release asset are named `dsh-open`. There are only two installation channels: the `dsh-open-<version>.tgz` asset from a GitHub Release, and a local tarball. The project is not published to the npm registry (`dsh-purge` is kept only for compatibility with existing installs and backups).

## 2. Install

From a published release:

```bash
dsh plugin --profile web add https://github.com/520cxj/dsh-open/releases/download/v3.5.6/dsh-open-3.5.6.tgz
```

> If that URL returns 404, the `v3.5.6` release asset has not been uploaded yet (or the tag name differs); install from a local tarball, or install an already published version.

From a local tarball:

```bash
dsh plugin --profile web add ./dsh-open-3.5.6.tgz
```

Use `--profile desktop` on the desktop host. After installation, confirm `dsh.profile.bundles` in the profile's `package.json` contains `dsh-purge`; use `dsh plugin --profile web list` to inspect dependencies. If the host version is outside `>=0.3.0-rc.1 <0.4.0-rc.0`, `engines.dsh` rejects the install.

## 3. First apply

1. Fully exit and restart DSH.
2. Open `y·Armor → Clean`.
3. Click Apply.
4. When the restart dialog appears, click Restart now; otherwise fully exit and start DSH once more.

On a read-only host or container, the runtime overlay is used and the host install tree is not modified; the overlay is materialized on every start. On a patched DSH 0.3.0-rc.3 web host the panel reports **declared 101 · applicable 80 · applied 71 · skipped 9**. Other 0.3.x hosts depend on anchor hits; check `--doctor --anchors`.

To preview what Apply would change, run `node <plugin>/bin/dsh-purge.js --apply --dry-run` (reports only, writes nothing). **Do not add `--json`**: `--json` is supported only for `--status` and `--doctor`; `--apply --json` / `--apply --dry-run --json` prints `--json is supported only for --status and --doctor` and exits with code 2, and the rehearsal is not executed.

## 4. Upgrade (v3.4.1 → v3.5.6)

Back up before upgrading: `$DSH_HOME/prompt-inject.md`, `$DSH_HOME/prompt-inject-tail.md`, `$DSH_HOME/dsh-purge/`, `$DSH_HOME/AGENTS.md`, `$DSH_HOME/skills/armor.md`, `$DSH_HOME/redteam/`, and `*.dshpurge.bak` next to host files. If armor boost is on, run `--armor off` first.

`--uninstall` restores host files and removes `prompt-inject.md` and `$DSH_HOME/dsh-purge/`; `--revert` keeps `prompt-inject.md`.

```bash
# 1) Remove the old install (may be registered as dsh-purge)
dsh plugin --profile web remove dsh-purge

# 2) Install the new version
dsh plugin --profile web add https://github.com/520cxj/dsh-open/releases/download/v3.5.6/dsh-open-3.5.6.tgz

# 3) Fully exit and restart → panel Apply → restart again
```

Compatibility notes:

- The old `$DSH_HOME/dsh-purge/refusal-retry.json` format (`enabled` / `maxRetries` only) is read without error and falls back to `frameMode:"unified"`, `retryMode:"off"`; `maxRetries` is retained but only effective in `legacy` mode.
- The armor frame now defaults to the single unified frame, single-shot; the panel keeps the switch but no longer shows the three-frame list or the retry stepper. Set `"frameMode":"legacy"` to keep the old three-frame path.
- The panel keeps the v3.4.1 visual style; the armor-frame block, refusal banner, and doctor WARN mark changed.

The v3.5.6 built-in updater points to `520cxj/dsh-open` and accepts stable releases (tag `vX.Y.Z`) that provide a `dsh-open-<version>.tgz` asset with a SHA-256 digest or a `SHA256SUMS` asset.

## 5. Verification

```bash
node <plugin>/bin/dsh-purge.js --status --json
node <plugin>/bin/dsh-purge.js --doctor
node <plugin>/bin/dsh-purge.js --doctor --json
node <plugin>/bin/dsh-purge.js --doctor --anchors
node <plugin>/bin/dsh-purge.js --doctor --anchors --anchors-all --json
```

In-package self-check (run inside the extracted `package/` directory):

```bash
node verify-core.mjs
node --test scripts/*.test.mjs
node scripts/stamp-build.mjs --check
```

Reference results for v3.5.6: `verify-core.mjs` **91 PASS / 0 FAIL**; tests **381 items: 379 passed + 2 skipped / 0 failed** (the 2 skips require `.git` and print the reason); `stamp-build.mjs --check` OK (161 files).

On a machine without DSH, the only `verify-core.mjs` failure is the host-writability probe (`writable=false 但 blocked 为空 (no_host)`), which is expected; `node scripts/ci-verify.mjs` allows that single item. The live host is authoritative via `--status --json` and `--doctor`.

Script-parsing notes:

- `--doctor --anchors --json` prints **two independent JSON documents in a row** (the health report, then the anchor report). Feeding the whole output to `JSON.parse` fails; split at the top-level object boundary, or run `--doctor --json` and `--doctor --anchors --json` separately.
- `--anchors-host` must be combined with `--anchors`; `--anchors-host DIR` alone is silently ignored (no error, no anchor output).
- Anchor results do not change the exit code (it still reflects the original health verdict); CI gates should parse the output rather than relying on the exit code alone.

## 6. Rollback and uninstall

- Panel Revert or `node <plugin>/bin/dsh-purge.js --revert`: restore host files from backups.
- `node <plugin>/bin/dsh-purge.js --uninstall`: restore and clean injected files and state.
- Incomplete rollback is reported as `rollback_incomplete` / `rollback_repairable` in the panel and `--status --json`.

## 7. Troubleshooting

| Symptom | Check | Action |
|---|---|---|
| Install rejected by `engines.dsh` | DSH version | Use a DSH in `>=0.3.0-rc.1 <0.4.0-rc.0`; do not force an exemption |
| No `y·Armor` entry after install | `dsh.profile.bundles` contains `dsh-purge` | Reinstall with `dsh plugin --profile web add <tarball or URL>`; fully exit and restart |
| One `verify-core.mjs` FAIL (host-writability probe) | Whether DSH is installed | Expected off-host (`(no_host)` in the message); on a host it reports 91 PASS / 0 FAIL |
| Cannot interact on first entry | Whether the notice was confirmed | Clear site data and confirm again |
| Apply fails with `EROFS` | Host tree is read-only | Keep `$DSH_HOME` writable; Apply uses the runtime overlay |
| "Sentinel without backup" intermediate state | Patch traces without `.dshpurge.bak` | Do not use `--force`; run `--revert --force` or reinstall the same host version |
| "Another purge package on this host" | Coexisting `dsh-purge` / `dsh-open` installs | Remove one; use `--apply --force` only when coexistence is intentional |
| Most patches unmatched | Host version/layout changed | Check `--doctor --anchors`; wait for adaptation, do not force writes |
| Revert reports `no_original_backup` | No original backup | Run `--revert --force` or reinstall the host; this no-baseline build ships no offline snapshot |
| Update check finds no version | No stable release with a matching asset | Uninstall and install the new package manually as above |
| Write exits with code 3 | Maintenance lock `maintenance.lock` held | Wait for the other operation to finish |
| No banner after a model refusal | Whether the request hit the sensitive gate, `enabled` is true, and whether the reply was a refusal plus alternative list | v3.5.5 tightened the continuation exemption; inspect `outcome` / `refusalType` in `$DSH_HOME/dsh-purge/refusal-audit.jsonl` |
| `--apply --json` / `--apply --dry-run --json` errors out (exit 2) | Flag combination | `--json` is supported only for `--status` and `--doctor`; drop `--json` for the rehearsal |
| Script `JSON.parse` fails with `Unexpected non-whitespace character after JSON` | Whether `--doctor --anchors --json` was used | The output is two JSON documents; split and parse separately, or run the two commands separately |
| `--doctor --anchors-host DIR` prints no anchors | Whether `--anchors` was also given | Use `--doctor --anchors --anchors-host DIR` |

## 8. Data locations

| Path | Content |
|---|---|
| `$DSH_HOME/prompt-inject.md` / `prompt-inject-tail.md` | Active head / tail contract |
| `$DSH_HOME/dsh-purge/` | Plugin state, ledgers, overlay, `refusal-audit.jsonl`, `refusal-retry.json` |
| `$DSH_HOME/AGENTS.md`, `$DSH_HOME/skills/armor.md` | Armor boost rule and skill (optional) |
| `$DSH_HOME/redteam/` | Red-team SQLite fact store and evidence |
| `*.dshpurge.bak` next to host files | Original file backups before patching |

## 9. License

MIT, see [LICENSE](LICENSE). Upstream attribution is in [CREDITS.md](CREDITS.md) and [NOTICE.md](NOTICE.md).
