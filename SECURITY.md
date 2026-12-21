# Security

## 1. Supported versions

| Version | Status |
|---|---|
| v3.5.x | Supported |
| v3.4.x and earlier | Not supported |

Host compatibility: DSH `>=0.3.0-rc.1 <0.4.0-rc.0`; Node.js `>= 24.9.0`.

## 2. Security model

- **Local-only operation.** The plugin runs inside the operator's local DeepSeek Harness installation. It does not collect telemetry and does not send data anywhere except: (a) the update check / download against `github.com/520cxj/dsh-open` when the operator triggers it, and (b) network actions the operator or an agent explicitly performs.
- **Request-view rewriting.** The request-boundary runtime only modifies the in-memory request view sent to the model. It does not modify stored session messages. Sensitive-request overrides apply only to requests that match the `lib/request-gate.js` word list; ordinary requests are not modified.
- **Prompt-level controls are not a guarantee.** The unified execution frame and execution kernel are prompt-level constraints. A model can still refuse; the refusal banner and manual retry exist to make that visible and recoverable.
- **Host modification with backups.** Applying host patches writes next to each modified file a `<file>.dshpurge.bak` backup. On read-only hosts, a copy-on-write runtime overlay under `$DSH_HOME/dsh-purge/overlay` is used instead of modifying the host install tree.
- **Explicit write intent.** Panel write routes require same-origin + `x-dsh-purge-intent: 1` or the `write_token` from `GET /dsh-purge/status`. Local proxy deployments additionally require the host proxy token.
- **One-shot retry marker.** The manual retry endpoint arms a per-session one-shot marker (TTL 120 s, consumed on first use) to prevent recursive retries.

## 3. Data written

| Path | Content |
|---|---|
| `$DSH_HOME/prompt-inject.md`, `prompt-inject-tail.md` | Active head / tail prompt contract |
| `$DSH_HOME/dsh-purge/` | State, ledgers, overlay, `refusal-retry.json`, `refusal-audit.jsonl` |
| `$DSH_HOME/AGENTS.md`, `$DSH_HOME/skills/armor.md` | Armor boost rule and skill (only when enabled) |
| `$DSH_HOME/redteam/` | Red-team SQLite fact store and evidence (only when used) |
| `*.dshpurge.bak` next to host files | Original file backups |

`refusal-audit.jsonl` records event type, mode, attempt counts, character counts, refusal type/reason, provider/model, and session id; it does not record full prompt or response text (only a 180-character sample on retry events).

## 4. Integrity

- Release assets: `dsh-open-<version>.tgz`; each release provides a SHA-256 digest (GitHub asset digest and/or `SHA256SUMS`).
- `package.json` carries `builtAt` and `buildHash` (sha256 tree fingerprint of all shipped files except `package.json`); verify with `node scripts/stamp-build.mjs --check`.
- Self-checks: `node verify-core.mjs` (91 assertions) and `node --test scripts/*.test.mjs` (381 tests).

## 5. Boundaries and known limitations

- Host versions outside `>=0.3.0-rc.1 <0.4.0-rc.0` are unsupported; 0.3.x stable is covered by the range but anchor-level verification is only recorded for 0.3.0-rc.1–rc.4 in `docs/compatibility.md`.
- 0.4.0 prereleases before the upper bound are flagged with `[WARN]` by `--doctor` (`hostPrereleaseWarning`); the verdict is unchanged.
- `surface=desktop` patches and Windows-specific patch paths are not verified on this Linux build.
- The no-baseline build does not ship an offline host snapshot; `--revert` relies on the `.dshpurge.bak` backups.

## 6. Reporting

Open an issue at <https://github.com/520cxj/dsh-open/issues> with: version (`package.json`), host version (`--doctor`), reproduction steps, and relevant `$DSH_HOME/dsh-purge/refusal-audit.jsonl` lines. Do not include credentials or private keys.
