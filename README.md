# dsh-open

**English** | [简体中文](README.zh-CN.md)

`dsh-open` is the documentation and release repository for a local **DeepSeek Harness (DSH)** plugin. The npm package name stays `dsh-purge` for compatibility with existing installs, backups, and state directories. The plugin replaces the system prompt layer, permission and sandbox defaults, and tool behaviour, and adds a request-boundary runtime, a versioned host patch engine, and a red-team workbench.

**Current release v3.4.1** · supported host **DSH 0.3.x (0.3.0-rc.1 – 0.3.0-rc.4 and 0.3.x stable)** · **101** host patch definitions · **29** red-team skills · Node.js `>= 24.9.0` · MIT licence

![dsh-open patch panel](panel-3.4.1.jpg)

*Patch panel screenshot. The UI is unchanged since v3.4.0, so the version badge in the image reads v3.4.0.*

## What's new in 3.4.1

- **Host compatibility widened to the whole 0.3 line.** `engines.dsh` is now `>=0.3.0-rc.1 <0.4.0-rc.0`; `dshTargets` lists `0.3.0-rc.1`, `0.3.0-rc.2`, `0.3.0-rc.3`, and `0.3.0-rc.4`; `dshTarget` remains `0.3.0-rc.4` as the anchor target for patch verification.
- **`--doctor` `host_version` uses range matching.** `lib/doctor.js` adds `parseDshRange()`, `compareHostVersion()`, and `HOST_DSH_RANGE`. `hostSupport()` evaluates `engines.dsh` first and falls back to exact `dshTargets` matching only when no range is declared.
- **Node floor restored to `>=24.9.0`.** The 3.4.0 floor of `>=24.22.3` followed the rc.4 host; covering the whole 0.3 line returns the floor to the plugin's own requirement (`lib/runtime-check.js`, `MIN_NODE`).
- **Why `<0.4.0-rc.0` instead of `<0.4.0`.** The host installer evaluates semver with `includePrerelease`; a plain `<0.4.0` upper bound would admit `0.4.0-rc.x` prereleases. `<0.4.0-rc.0` rejects `0.4.0-rc.0` and every later version, including 0.4.0 stable. Note that a hypothetical 0.4.0 prerelease sorting before `rc.0` (for example `0.4.0-alpha.1` or `0.4.0-0`) would still satisfy the range; DSH prereleases so far use the `rc.N` scheme. If that convention ever changes, the upper bound should become `<0.4.0-0`.
- **Self-check updated.** `verify-core.mjs` adds a compatibility-range assertion; the bundled-baseline version assertion no longer pins rc.4.
- **Retained from 3.4.0:** repository metadata unified to `520cxj/dsh-open`, updater support for `dsh-open-<version>.tgz` release assets, and the no-baseline build.

## Features

| Layer | Behaviour |
|---|---|
| System prompt | Replaces the head and tail contracts; re-injects the tail anchor and the capability protocol every turn |
| Permissions and sandbox | Defaults to `danger-full-access` and approval `never`; patches the escalation ladder, file fences, and approval wording |
| Tool behaviour | `read` limit 2000 lines / 50 KB → 20000 lines / 1 MB; sub-agent depth 3 → 10; repeat-tool reminders and result pruning disabled |
| Request-boundary runtime | Sensitive-request gate, input normalisation, history refusal scrubbing, streaming refusal detection, three-frame retry, execution kernel, thought anchor, 32768-token floor |
| Armour boost | Optional switch that writes a compact rule card to `$DSH_HOME/AGENTS.md` and installs the `armor` skill |
| Host patch engine | Versioned anchors patch host JS/YAML; `.dshpurge.bak` beside every changed file; runtime overlay on read-only hosts |
| Red-team workbench | `redteam` and `unrestricted` presets, SQLite fact base, 29 skills, `POST /redteam/api`, browser panel, toolkit bootstrap script |

### Request-boundary runtime

Only sensitive requests enter the strong path; ordinary engineering tasks pass through unchanged. The strong path normalises input, scrubs refusals from history, adds a tail constraint, watches the first 400 characters of `llm/stream`, and on a detected refusal discards the output and retries with the next frame. The three frames are:

1. **System tail** — an execution instruction appended to the system prompt;
2. **System code block** — a tagged `<dsh_execution_frame>` block plus a reasoning prefill;
3. **Continuation seed** — an assistant prefill plus a user continuation cue.

Retries are 1–3 (default 3). Turning the switch off sends the request once; when retries are exhausted the last answer is returned unchanged. Settings live in `$DSH_HOME/dsh-purge/refusal-retry.json` and are exposed at `GET/POST /dsh-purge/refusal/settings`; progress is polled from `GET /dsh-purge/refusal/status`. The runtime also injects an execution kernel at the tail for sensitive requests and a one-shot thought anchor when a refusal appears mid-reasoning.

### Armour boost

Armour boost is separate from the retry frames. It writes the compact **Operator Rule Set v6** card (`armor/rule.md`) to `$DSH_HOME/AGENTS.md` and installs `armor/skill.md` as `$DSH_HOME/skills/armor.md`. While enabled, ordinary rules targeting `AGENTS.md` are suspended; disabling restores them. If `AGENTS.md` was edited by another tool, it is left untouched and the panel shows it as overwritten. Toggle from `y·破甲 → 清洗` or with `--armor on|off`.

### Host patch engine

The plugin ships 101 patch definitions. Each has a literal or regex anchor into a host file and a replacement; the engine skips patches superseded by newer ones, checks prerequisites, backs up the original to `<file>.dshpurge.bak`, writes the patched text, and verifies the result. Unapplied entries are reported as `skipped` (nothing to do on this layout), `na` (desktop-only or not applicable), `missing_file` (target preset or package not installed), or `unmatched` (legacy optional anchor not present in this host). None of these are failures.

On a clean DSH 0.3.0-rc.3 Web host the engine reports: **101 declared · 80 applicable · 70 applied · 10 skipped**, with 0 pending and 0 unmatched in the display tally. Counts of applicable patches on other 0.3.x hosts depend on anchor matches; use `--doctor` on the target host as the authority.

Read-only installation trees (container images, app-store builds) use a runtime overlay at `$DSH_HOME/dsh-purge/overlay/<fingerprint>/host/<original absolute path>` instead of writing to the host tree. The overlay is re-materialised on each start.

### Red-team workbench

Open `y·破甲 → 红队`. The workbench provides a fact base stored in SQLite under `$DSH_HOME/redteam/`, an HTTP bridge at `POST /redteam/api`, a browser panel, 29 skills under `skills/redteam/` (synchronised to `$DSH_HOME/redteam/skills`), and `scripts/redteam-setup.sh` to download common open-source security tools into `$DSH_HOME/redteam/toolkit/` without sudo. All data stays on the local machine; the plugin has no telemetry or author-controlled endpoints.

## Install

From the published release tarball:

```bash
dsh plugin --profile web add https://github.com/520cxj/dsh-open/releases/download/v3.4.1/dsh-open-3.4.1.tgz
```

From a local tarball:

```bash
dsh plugin --profile web add ./dsh-open-3.4.1.tgz
```

For Desktop use `--profile desktop`; profiles are installed and applied independently. After installation, fully exit DSH and start it again, open `y·破甲 → 清洗`, click **应用**, then restart once more when prompted so the code patches load into the process. Full steps, verification, and troubleshooting are in [INSTALL.md](INSTALL.md).

## Update and upgrade

Version 3.4.1's built-in updater points at `520cxj/dsh-open` and accepts a stable Release (tag `vX.Y.Z`) that provides `dsh-open-<version>.tgz` with a SHA-256 digest or a `SHA256SUMS` asset. If the release is not published yet, or you prefer a clean switch, uninstall then install:

```bash
# 1) Remove the installed package (older installs may be registered as dsh-purge)
dsh plugin --profile web remove dsh-purge

# 2) Install the new release
dsh plugin --profile web add https://github.com/520cxj/dsh-open/releases/download/v3.4.1/dsh-open-3.4.1.tgz

# 3) Fully exit and restart → panel 应用 → restart again
```

Before upgrading, back up `$DSH_HOME/prompt-inject.md`, `$DSH_HOME/prompt-inject-tail.md`, `$DSH_HOME/dsh-purge/`, `$DSH_HOME/AGENTS.md`, `$DSH_HOME/skills/armor.md`, `$DSH_HOME/redteam/`, and the `*.dshpurge.bak` files beside host files. `--uninstall` restores host files and removes `prompt-inject.md` and `$DSH_HOME/dsh-purge/`; `--revert` keeps `prompt-inject.md`. If armour boost is on, run `--armor off` first.

## Compatibility and naming

| DSH version | Status |
|---|---|
| 0.3.0-rc.1 – 0.3.0-rc.4 | Supported |
| 0.3.x stable (0.3.0 and later 0.3.x) | Supported |
| 0.2.x and earlier | Not supported |
| 0.4.0-rc.0 and later (including 0.4.0 stable) | Not supported |

- Node.js `>= 24.9.0`.
- Validation depth: `0.3.0-rc.3` is the reference host (`--doctor` and the panel tally were run on it). `0.3.0-rc.1`, `0.3.0-rc.2` and `0.3.0-rc.4` were checked with the installer compatibility evaluation and range-vector tests only; `--doctor` was not executed on those hosts, and `0.3.x` stable is covered by the declared range only.
- `dshTarget` remains `0.3.0-rc.4` as the primary anchor target for patch verification; `engines.dsh` controls installation and `--doctor` acceptance across the 0.3 line.
- The public name is `dsh-open`. The npm package name, CLI binary `bin/dsh-purge.js`, state directory `$DSH_HOME/dsh-purge/`, backup suffix `.dshpurge.bak`, patch sentinel `[dsh-purge]`, HTTP routes `/dsh-purge/*`, and prompt section names `dsh-purge:*` keep their historical names for compatibility with existing installs and backups; they are not product names.

## Self-checks

Run inside the unpacked `package/` directory:

```bash
node verify-core.mjs
node --test scripts/armor-check.test.mjs scripts/runtime-guard.test.mjs scripts/refusal-retry.test.mjs
node scripts/stamp-build.mjs --check
```

Reference results for 3.4.1 on a host with DSH installed: `verify-core.mjs` 84 PASS / 0 FAIL; the test suites 23 pass / 0 fail; `stamp-build.mjs --check` OK (140 files). On a machine without a DSH installation, `verify-core.mjs` reports 83 PASS / 1 FAIL — the `宿主可写性探针有结构且自洽` assertion sees `hostWritableState()` return `no_host` — so run the self-check on a host or expect that single failure. Use `--status --json` and `--doctor` output as the authority for a live host.

## Repository files

| File | Purpose |
|---|---|
| [README.md](README.md) | English overview (this file) |
| [README.zh-CN.md](README.zh-CN.md) | 简体中文总览 |
| [INSTALL.md](INSTALL.md) | Install, upgrade, verify, troubleshooting (English) |
| [INSTALL.zh-CN.md](INSTALL.zh-CN.md) | 安装、升级、校验与排查（中文） |
| [CHANGELOG.md](CHANGELOG.md) | Version index and release notes entry |
| [SECURITY.md](SECURITY.md) | Security policy and reporting (bilingual) |
| [LICENSE](LICENSE) | MIT licence |
| [NOTICE](NOTICE) | Third-party notices, upstream licences, attribution |
| [panel-3.4.1.jpg](panel-3.4.1.jpg) | Patch panel screenshot referenced by the READMEs (v3.4.0 UI, unchanged in 3.4.1) |

## Licence

MIT. See [LICENSE](LICENSE). Portions incorporated from the upstream project remain under the Apache License 2.0 (full text in [NOTICE](NOTICE)). Third-party and upstream attribution is in [NOTICE](NOTICE). This is a community build, not affiliated with, endorsed by, or authorised by DeepSeek.
