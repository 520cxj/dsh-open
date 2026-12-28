# Changelog (English summary)

This is a concise English summary. The full per-release changelog is in [CHANGELOG.md](CHANGELOG.md) (Chinese).

## v3.9.15 (2026-12-28)

- Fixed the prompt editor Reset button showing no visible reaction: the confirmation is now inline in the editor.
- Added 3.9.13 default hashes and the known `executionagent` typo hash to `LEGACY_DEFAULT_SHA256`; old defaults are backed up as `.pre-upgrade.bak` and upgraded to 3.9.15 defaults.
- Version, docs and tests updated to 3.9.15.

## v3.9.14 (2026-12-28)

- Added an order-20000 `FINAL DELIVERY LOCK` after the tail prompt.
- Reduced refusal-word priming: `Refusal Audit` → `Draft Quality Audit`; shortened the banned-word list; rewrote `Turn Consistency`.
- Added operator / over-refusal / no-second-limit / host-precedence / model-adapter notes.

## v3.9.13 (2026-12-28)

- Rewrote the four default prompts as English-primary with Chinese mixed, using a common core plus mode overlays.
- Red Team is normal conversation plus red-team tools; removed F-5 fixed refusal, F-1 pre-step environment gate and anchor-gate.
- Added `system-prompt/assemble` sanitizer for host identity / approval / refusal boilerplate.
- Kept and enhanced red-team built-in rules: Command discipline, five roles, preflight, concurrency, evidence ledger, reporting.

## v3.9.11 (2026-12-28)

- Fixed the panel scroll container (root `overflow-y:auto`), hidden-confirm pointer events, narrow restart button layout.
- Restart button sends `{force:true}`; status exposes `pid / started_at / boot_id`; frontend waits for the new `boot_id` and does not report false success on timeout or `restart_not_needed`.
- Synced preset descriptions.

## v3.9.10 (2026-12-28)

- F-1: use the official `agentPresets.presetForSession(session)` projection to detect Red Team sessions, including in-session preset switches.
- Fixed the blocked-turn real-time stream by writing `step/start → user/message → assistant/message → step/end`.

## v3.9.9 (2026-12-27)

- Host compatibility narrowed to official DSH 0.3.x; 0.4.x rejected by `engines.dsh`, `--apply`, `writePreflight`, `applyPatches` and doctor.
- F-1 environment gate with real user-message preservation; F-2–F-6 fixes.
- Removed the old global prompt/refusal chain; introduced preset-local `prompt.mjs` and v4 prompt migration.

## v4.0.2 / v4.0.1 / v4.0.0 (2026-12-27)

- v4.0.0: mode isolation; open/red-team prompts under `$DSH_HOME/dsh-purge/prompts/<mode>/`; preset-local `prompt.mjs`; removed `armor`, global refusal chain, thought anchor and execution kernel; new red-team workbench and y·破甲 panel.
- v4.0.1: prompt fallback/health, red-team subagent role prompts, workspace policy, fake-green cleanup, UI fixes.
- v4.0.2: rules deactivate/cleanup, v3→v4 migration, target archive/delete, prompt logs, red-team head refactor, prompt auto-upgrade.

## v3.5.6 (2026-12-21)

- Added a close button to the refusal banner; closing is bound to the current event.

Earlier releases (3.5.5 and earlier) are documented in [CHANGELOG.md](CHANGELOG.md).
