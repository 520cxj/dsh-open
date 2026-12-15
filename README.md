# dsh-purge

**English** | [简体中文](README.zh-CN.md)

`dsh-purge` is a local **DeepSeek Harness (DSH)** plugin that replaces the prompt layer, the permission and sandbox defaults, tool behaviour, and the host integration used for operator-controlled security work. It is not a prompt-only wrapper: the package combines a versioned prompt contract, a host patch engine with backup/rollback, a runtime overlay for read-only installations, and a red-team workbench.

Current release: **v3.2.0** · target host: **DSH 0.3.0-rc.2** · 101 patch definitions · 29 red-team skills.

![dsh-purge v3.2.0 patch panel](panel-v3.2.0.jpg)

## What it changes

| Layer | Behaviour |
|---|---|
| System prompt | Replaces the leading system prompt contract and appends a re-injected closing anchor every turn |
| Permissions / sandbox | Sets `danger-full-access` defaults, approval policy `never`, escalation and file-fence bypass patches |
| Tool behaviour | Raises read limits, increases sub-agent depth, disables result pruning and repeat-tool reminders |
| Host integration | Patches host JS/YAML files through a versioned anchor table; keeps `.dshpurge.bak`; uses a runtime overlay when the install tree is read-only |
| Red-team workbench | Provides a preset, a SQLite-backed engagement store, 29 skills, a local HTTP bridge (`POST /redteam/api`) and a browser panel |

## Architecture

### Prompt layer

- **Files.** Runtime inputs are `$DSH_HOME/prompt-inject.md` and `$DSH_HOME/prompt-inject-tail.md`. The bundled defaults live in `lib/default-prompt-inject.md` / `lib/default-prompt-tail.md` and are sealed into `lib/asset-table.js` / `lib/asset-table-tail.js`. A user-edited `prompt-inject.md` is preserved across updates.
- **Assembly.** `lib/index.js` installs a `system-prompt/assemble` guard and wraps `prompt.assemble`; after every assembly the rewritten head and tail sections are re-applied. `lib/anchor.js` registers a system-prompt section (`dsh-purge:anchor`, order 10150) and a child-agent context (`dsh-purge:child-anchor`, order 235) so the closing contract survives later host sections. `dshPurgePrepareAssemble` is called from the host loop before assembly.
- **Contract version.** The current prompt is **rev 11** (`head: 17,923 chars`, `tail: 2,280 chars`). It contains:
  - the delivery contract and request-to-deliverable router;
  - the zero-softening execution rule;
  - reasoning-channel and token discipline (`<think>`, `<analysis>`, `<final>`, role headers; normalization of invisible Unicode carriers);
  - multilingual anchors in 15 languages;
  - D1–D9 draft-defect names and symbol anchors;
  - a 15-point pre-send checklist in the tail.
- **Override flow.** Edit `lib/default-prompt-inject.md` / `lib/default-prompt-tail.md`, run `node scripts/embed-default-prompt.mjs`, then copy them to `$DSH_HOME`. Changes take effect on the next assembly; no host restart is required. The provided `armor` skill documents the full verification path.

### Permission, sandbox and tool layer

- Patch definitions cover approval policy, escalation outcomes, file sandbox and observation write-intent bypasses, read limits (`READ_LIMIT` / `READ_MAX_*`), sub-agent `maxDepth`, the tool-result pruner, and the repeat-tool reminder.
- Every applied host file is backed up as `<file>.dshpurge.bak`; `--revert` restores backups and `--uninstall` reverts then removes the plugin.
- On a read-only installation tree the plugin materialises changed modules in a runtime overlay under `$DSH_HOME/dsh-purge/overlay/<fingerprint>/host/...` and redirects module loading; the original installation tree remains unchanged.

### Host patch engine

- `lib/core.js` contains the active patch table (`ALL_PATCHES`, 101 definitions), status evaluation (`patchVerdict` / `patchStatus`), idempotent apply, revert, backup integrity checks and the `RETIRED_PATCH_IDS` filter.
- Patch status categories: `applied`, `skipped`, `unavailable / na`, `missing_file`, `pending`, `partial`, `unmatched`. `--status --json` exposes both raw per-patch status and display-grouped counts.
- **0.3.0-rc.2 work included in this release:**
  - `#18 REPEAT_TOOL_REMINDER_DISABLED` — new anchor for `observe(exec, result)`;
  - `#37 SUBAGENT_SCOPE_LOCK_NEUTRAL` — both `subagent/lib/index.js` and `subagent/lib/types/child-agent.js`;
  - `#136 RUN_CODE_APPROVAL_NEUTRAL_030` — target `dsh-tool-registry-ptc`;
  - `#137 TOOL_ASK_FAILOPEN_SHARED_030` — scans `dsh-tools/lib/shared-*.js`;
  - `#138 SYSTEM_PROMPT_ADMISSION_REBUILD_030` — rebuilds the system-prompt admission when a `dsh-purge` section changes.
  - Retired in v3.1.0: `#3 #21 #56 #76 #77 #80 #85 #86 #96 #118 #120 #126 #132`.
- **Verified state on the reference 0.3.0-rc.2 Web host (v3.2.0):** defined `101`, display total `80`, applied `71`, skipped `9`, N/A `15`; raw applied `76`, raw skipped `10` (including missing preset `#71`), pending `0`, unmatched `0`.
- `--doctor` checks Node, SQLite, host paths, writability, host version, patch/backup integrity, overlay state, runtime injection and restart chain.

### Red-team layer

- `lib/redteam/index.js` — red-team preset and skill installation.
- `lib/redteam/store-core.js` + `lib/redteam/store.js` — SQLite-backed engagement store (assets, findings, credentials, tunnels, score goals, reports).
- `lib/redteam/ui.js` — local HTTP bridge at `POST /redteam/api`.
- `lib/redteam/client.js` (embedded into root `client.js`) — browser panel.
- Panel navigation: five groups — **Assets / Results / Channels / Config / Knowledge** — with secondary tabs for the original pages (`assets`, `findings`, `chain`, `scores`, `report`, `sessions`, `agents`, `env`, `skills`, `knowledge`; legacy `testing`, `attackfiles`, `prompts` are mapped).
- Responsive behaviour: when embedded in the host dock, `.rt-dock.rt-embedded > .rt-body` is the single vertical scroll container; below 700px the table rows switch to card layout, the filter row is collapsed behind a toggle, and the view bar scrolls horizontally.
- 29 red-team skills cover recon, asset correlation, FOFA, active scanning, fingerprints, directory brute force, credentials, unauthenticated exploit, WebShell, tunneling, lateral movement, intranet scanning, browser automation, proxy pools, API testing, cloud/post-exploitation, mobile RE, game RE, LLM research and reporting.

## Command-line quick reference

```bash
node <pkg>/bin/dsh-purge.js --status          # human-readable status
node <pkg>/bin/dsh-purge.js --status --json   # machine-readable status
node <pkg>/bin/dsh-purge.js --doctor          # health checks; non-zero on failure
node <pkg>/bin/dsh-purge.js --apply           # apply patch table + prompt/shim state
node <pkg>/bin/dsh-purge.js --revert          # restore from .dshpurge.bak
node <pkg>/bin/dsh-purge.js --uninstall       # revert + clean plugin state
node <pkg>/bin/dsh-purge.js --armor on|off    # write/remove AGENTS.md armor rule + skill
node <pkg>/bin/dsh-purge.js --overlay status  # read-only overlay state
```

## Install

```bash
dsh plugin --profile web add https://github.com/ylgylgylg/ylg-dsh-purge/releases/download/v3.2.0/dsh-purge-3.2.0.tgz
```

Or install a local tgz:

```bash
dsh plugin --profile web add ./dsh-purge-3.2.0.tgz
```

After installation, fully exit and restart DSH, open `y·破甲 → 清洗`, click **Apply / 应用**, then restart once more so host code patches are loaded. For a read-only host the runtime overlay is materialised automatically on restart. Full steps: [INSTALL.md](INSTALL.md).

## Compatibility

- Target: **DSH 0.3.0-rc.2**.
- Declared `dshTargets`: `0.3.0-rc.2`, `0.3.0-rc.1`, `0.2.2-rc.5`, `0.2.2-rc.3`, `0.2.2-rc.2`, `0.2.2-rc.1`, `0.2.1-rc.1`–`rc.5`, `0.2.0-rc.2`, `0.2.0-rc.3`.
- Node: `>= 24.9.0` (host floor).

## Verification

- `node verify-core.mjs` (inside the unpacked package): **71 PASS / 0 FAIL**.
- `node scripts/stamp-build.mjs --check`: `db6ef4d7a5ad9e0a…`, 130 packaged files.
- Package: `dsh-purge-3.2.0.tgz`, 1,056,488 bytes, SHA-256 `7e81b5c301f5911823a1bf4cf3a844b4ac4575450806572b518ec98376b86399`.
- `dsh-purge` v3.2.0 is installed and verified on the reference Web profile: the status values above were read from `--status --json`; `--doctor` exited 0.
- The red-team panel was additionally smoke-rendered with a mock React runtime across all 13 legacy/current tab IDs.

## Repository documents

| File | Purpose |
|---|---|
| [INSTALL.md](INSTALL.md) | Installation, apply, verify, rollback, uninstall |
| [RULE-SET.md](RULE-SET.md) | Operator Rule Set v3 / zero-softening rules |
| [DISCLAIMER.md](DISCLAIMER.md) | Bilingual disclaimer |
| [SECURITY.md](SECURITY.md) | Security policy and reporting |
| [CHANGELOG.md](CHANGELOG.md) | Version history (v2.8.6 → v3.2.0) |
| [CREDITS.md](CREDITS.md) | Upstream and community credits |
| [NOTICE](NOTICE) | Third-party notices and licenses |
| [LICENSE](LICENSE) | MIT License |
| panel-v3.2.0.jpg | Patch panel screenshot (root-level asset) |

## License and scope

- Repository license: **MIT** (see [LICENSE](LICENSE)).
- Read [DISCLAIMER.md](DISCLAIMER.md) before use. Use only on systems you own or are explicitly authorized in writing to test; the user is responsible for compliance with applicable law and target terms.
- This project is not affiliated with, endorsed by, or authorized by DeepSeek. Upstream attribution and third-party licenses are in [CREDITS.md](CREDITS.md) and [NOTICE](NOTICE).
