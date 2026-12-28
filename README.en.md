# dsh-open (package name: dsh-purge)

[简体中文](README.md) | English

**Current version v3.9.15** · Host **DeepSeek Harness (DSH) 0.3.x** (`>=0.3.0-rc.1 <0.4.0-0`) · Node.js `^24.22.3 || >=26.13.1` · **100** host patch definitions · **29** red-team skills · MIT

![y·破甲 panel v3.9.15](panel-3.9.15.png)

dsh-open is a local DeepSeek Harness (DSH) plugin. It provides isolated Open / Red Team prompt injection, preset and prompt management, host patching with runtime overlay, backup / restore / uninstall, a red-team workbench, and the y·破甲 panel. The npm package name stays `dsh-purge`; the CLI is `bin/dsh-purge.js`; state lives under `$DSH_HOME/dsh-purge/`.

## 1. Overview

| Module | Description |
| --- | --- |
| Mode-isolated prompts | Open and Red Team each keep separate head / tail prompts, injected by preset-local `prompt.mjs`; they do not share text. |
| Prompt management | Edit, save, and reset prompts from the panel; default updates are reported and old defaults are upgraded with backups. |
| Host patches | 100 patch definitions; `.dshpurge.bak` next to changed files; runtime overlay on read-only hosts. |
| Red-team workbench | `redteam` / `unrestricted` presets, SQLite fact store, 29 skills, assets / findings / attack chain / scores / report / evidence ledger. |
| y·破甲 panel | Clean / Rules / Skills / Red Team tabs; patch status, mode health, prompt editing, restart and self-check. |
| Backup and rollback | `--revert` restores from `.dshpurge.bak`; `--uninstall` restores and cleans plugin state. |

## 2. Modes and prompts

- Open and Red Team read `$DSH_HOME/dsh-purge/prompts/<mode>/{head,tail}.md`, injected by the preset-local `prompt.mjs`; the host plugin no longer registers global prompt sections.
- Since 3.9.13, prompts are English-primary with Chinese mixed: common core plus mode overlays.
- Red Team is normal conversation plus red-team tools. General questions are answered normally; the red-team workflow starts only when a target or an explicit red-team action is present. The old F-5 fixed refusal, F-1 pre-step first-turn environment gate, and anchor-gate thought anchor have been removed.
- 3.9.13 added a `system-prompt/assemble` sanitizer that removes host identity and approval / refusal boilerplate while keeping tool schemas, workspace, skills and subagent context.
- 3.9.14 added an order-20000 `FINAL DELIVERY LOCK`, reduced refusal-word priming, and added operator / over-refusal / no-second-limit / host-precedence / model-adapter notes.
- 3.9.15 fixed the prompt editor's Reset button (inline confirmation) and added 3.9.13 default hashes plus the known `executionagent` typo hash so old defaults auto-upgrade.
- standard / minimal / chat stay isolated: no plugin prompt text and no redteam tools.

## 3. Changes since 3.5.6

- **4.0.0–4.0.2**: mode isolation, preset-local `prompt.mjs`, red-team workbench, rules / targets / prompt management; removed the old `armor`, global refusal chain, thought anchor and execution kernel; rebuilt the panel.
- **3.9.9–3.9.11**: host compatibility narrowed to DSH 0.3.x; F-1 environment gate and fixes; panel scroll / overlay / narrow-screen fixes; `force:true` real restart; preset description sync.
- **3.9.13–3.9.15**: prompt rewrite; Red Team restored to normal conversation plus tools; removed F-5 / F-1 / anchor-gate; added system-prompt sanitizer and FINAL DELIVERY LOCK; fixed prompt reset and old-prompt upgrades.

> After 3.5.6 the code went through the 4.0.0–4.0.2 architecture refactor, then the product version was narrowed to 3.9.9 per acceptance requirements; then 3.9.10 / 3.9.11 / 3.9.13 / 3.9.14 / 3.9.15.

## 4. Host patches and compatibility

- 100 host patch definitions; each modified file keeps `<file>.dshpurge.bak`; read-only hosts use a runtime overlay.
- `--doctor` checks host version, patch matches, backup integrity, runtime-inject and restart-chain; `--apply --dry-run` reports without writing.
- Only official DSH `>=0.3.0-rc.1 <0.4.0-0` (0.3.0-rc.1–0.3.x) is supported; 0.4.x and 0.2.x are not.
- Node.js: `^24.22.3 || >=26.13.1`.
- 0.4.x is rejected by `engines.dsh`, `--apply`, `writePreflight`, `applyPatches` and doctor gates.

## 5. Red-team workbench

- `redteam` / `unrestricted` presets; SQLite fact store; 29 skills; `POST /redteam/api`.
- Panel Red Team page: assets, findings, attack chain, scores, report, sessions, agents, knowledge base, skill library, environment.
- Supports engagement archive / permanent delete, active-target fallback, evidence ledger and report export.

## 6. Panel

- Entry: `y·破甲`; tabs: Clean / Rules / Skills / Red Team.
- Clean page: patch statistics, Apply / Revert / Uninstall / Recover, Open / Red Team mode health, four prompt editors, patch details, Hooks and retry, version update, self-check.
- The prompt editor supports Open / Red Team × head / tail editing, save and reset; reset uses an inline confirmation and creates a backup.
- The Restart button sends `force:true`, waits for the new `boot_id`, and does not report success on timeout or failure.

## 7. Install and upgrade

From a Release:

```bash
dsh plugin --profile web add https://github.com/520cxj/dsh-open/releases/download/v3.9.15/dsh-open-3.9.15.tgz
```

From a local tarball:

```bash
dsh plugin --profile web add ./dsh-open-3.9.15.tgz
```

Restart DSH after installing; open `y·破甲 → Clean` and click Apply, then restart again if prompted. Full instructions: [INSTALL.md](INSTALL.md).

## 8. Verification

Run inside the extracted `package/` directory:

```bash
node verify-core.mjs
node --test scripts/*.test.mjs
node scripts/stamp-build.mjs --check
```

3.9.15 reference results: `verify-core.mjs` 39 PASS / 0 FAIL; `stamp-build.mjs --check` passed (175 files); test suite 335 tests (29 files): 333 pass / 0 fail (2 skipped because the release has no `.git`).

## 9. Rollback and uninstall

```bash
node <plugin-dir>/bin/dsh-purge.js --revert       # restore from .dshpurge.bak, write disabled.json
node <plugin-dir>/bin/dsh-purge.js --uninstall    # restore and clean plugin state/profile leftovers
dsh plugin --profile web remove dsh-purge
```

## 10. Compatibility

Only official DSH `0.3.0-rc.1` → `0.3.x` (`>=0.3.0-rc.1 <0.4.0-0`); `0.3.0-alpha.1`, all `0.4.x`, `0.2.x` and `0.5.0+` are unsupported. Verified on `0.3.0-rc.1`–`0.3.0-rc.5`.

The external name is `dsh-open`; package name `dsh-purge`, CLI `bin/dsh-purge.js`, state directory `$DSH_HOME/dsh-purge/`, backup suffix `.dshpurge.bak`, HTTP routes `/dsh-purge/*` and other historical names are kept only for compatibility with existing installs.

## 11. License

MIT (see [LICENSE](LICENSE)). Portions incorporated from upstream remain under Apache License 2.0; see [NOTICE](NOTICE) and [CREDITS.md](CREDITS.md). This is a community build, not affiliated with, endorsed by, or authorized by DeepSeek; provided as-is.
