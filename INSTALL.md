# Install, Upgrade and Troubleshooting

Applies to dsh-open **v3.9.15** (package name `dsh-purge`).

## 1. Requirements

- DSH: `0.3.0-rc.1` – `0.3.x` (`engines.dsh`: `>=0.3.0-rc.1 <0.4.0-0`); 0.4.x and 0.2.x are not supported.
- Node.js: `^24.22.3 || >=26.13.1`.
- Profile: `web` or `desktop`; install and apply separately. This document uses `web`.
- The profile and state directory must be writable; read-only hosts use a runtime overlay.
- Reference host: `0.3.0-rc.5`; `0.3.0-rc.1`–`rc.5` are verified.

`$DSH_HOME` defaults to the host-resolved home (usually `~/.dsh`). The plugin installs as `dsh-purge`; the repository and release asset are named `dsh-open`.

## 2. Install

From a published Release:

```bash
dsh plugin --profile web add https://github.com/520cxj/dsh-open/releases/download/v3.9.15/dsh-open-3.9.15.tgz
```

From a local tarball:

```bash
dsh plugin --profile web add ./dsh-open-3.9.15.tgz
```

Use `--profile desktop` for the desktop host. After installation, confirm that `dsh.profile.bundles` contains `dsh-purge`; use `dsh plugin --profile web list` to check the dependency. A host outside `>=0.3.0-rc.1 <0.4.0-0` is rejected by `engines.dsh`.

## 3. First apply

1. Fully exit and restart DSH (not just close the window).
2. Open `y·破甲 → 清洗`.
3. Click `应用补丁`.
4. If a restart dialog appears, click restart; otherwise fully exit and start DSH again.

Read-only hosts and containers use a runtime overlay; the host install tree is not modified, and the overlay is re-materialized at each start. On a patched DSH 0.3.0-rc.5 web host, the panel reports: declared 100 · applicable 79 · applied 70 · skipped 9. Other hosts depend on anchor matches; use `--doctor`.

Preview a write without changing files:

```bash
node <plugin-dir>/bin/dsh-purge.js --apply --dry-run
```

## 4. Upgrade to v3.9.15

Back up before upgrading: `$DSH_HOME/dsh-purge/`, prompt files under `$DSH_HOME/dsh-purge/prompts/`, `$DSH_HOME/AGENTS.md`, `$DSH_HOME/redteam/`, and host `*.dshpurge.bak` files.

```bash
dsh plugin --profile web remove dsh-purge
dsh plugin --profile web add ./dsh-open-3.9.15.tgz
# fully exit and restart DSH → panel Apply → restart again
```

3.9.15 requires a restart after install and `--apply` so the new preset modules and upgraded prompts take effect. Existing 3.9.13/3.9.14 defaults are backed up as `.pre-upgrade.bak` and upgraded; user-edited prompts are preserved. The prompt editor's Reset button now uses an inline confirmation.

Migration rules: old custom `prompt-inject.md` / `prompt-inject-tail.md` move to `$DSH_HOME/dsh-purge/prompts/open/{head,tail}.md` with `.v3.bak` backups; old defaults are not migrated; `refusal-retry.json` and `refusal-audit.jsonl` are archived to `$DSH_HOME/dsh-purge/archive-v3/`; red-team SQLite, rules and normal skills are kept.

## 5. Verify

`<plugin-dir>` is usually `$DSH_HOME/profiles/web/node_modules/dsh-purge`; the CLI is `bin/dsh-purge.js`:

```bash
node <plugin-dir>/bin/dsh-purge.js --status --json
node <plugin-dir>/bin/dsh-purge.js --doctor
node <plugin-dir>/bin/dsh-purge.js --doctor --anchors
```

Package self-check (inside the extracted `package/` directory):

```bash
node verify-core.mjs
node --test scripts/*.test.mjs
node scripts/stamp-build.mjs --check
```

3.9.15 reference results: `verify-core.mjs` 39 PASS / 0 FAIL; `stamp-build.mjs --check` passed (175 files); test suite 335 tests (29 files): 333 pass / 0 fail (2 skipped because the release has no `.git`).

## 6. Rollback and uninstall

```bash
node <plugin-dir>/bin/dsh-purge.js --revert       # restore from .dshpurge.bak, write disabled.json
node <plugin-dir>/bin/dsh-purge.js --uninstall    # restore and clean plugin state/profile leftovers
node <plugin-dir>/bin/dsh-purge.js --overlay status
```

## 7. Troubleshooting

| Symptom | Check | Action |
| --- | --- | --- |
| Install rejected by `engines.dsh` | DSH version | Use `0.3.0-rc.1`–`0.3.x`; 0.4.x is unsupported. |
| No `y·破甲` entry in the panel | profile bundles contain `dsh-purge`? | Reinstall and fully restart. |
| Prompts not injected | Panel Clean → mode health | Check `/dsh-purge/mode-health`; confirm the preset has `prompt.mjs`. |
| Open / Red Team prompts mixed | Separate prompt files? | Check `$DSH_HOME/dsh-purge/prompts/<mode>/` and the preset `prompt.mjs`. |
| Apply fails with EROFS | Host directory read-only | Keep `$DSH_HOME` writable; apply uses runtime overlay. |
| Many patch misses | Host version/layout changed | Inspect `--doctor --anchors`; do not force writes; 0.4.x is rejected. |
| Exit code 3 | `maintenance.lock` held | Wait for the other operation or confirm the holder exited. |
