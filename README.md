# dsh-open

**English** | [简体中文](README.zh-CN.md)

`dsh-open` is the documentation and release-notes repository for a local **DeepSeek Harness (DSH)** plugin. The plugin replaces the prompt layer, permission and sandbox defaults, and tool behaviour, and adds a request-boundary runtime, a host patch engine, and a red-team workbench.

Current release **v3.3.4** · target host **DSH 0.3.0-rc.3** · **101** host patch definitions · Node.js `>= 24.9.0` · MIT licence

![dsh-open patch panel](panel-v3.3.4.jpg)

## Update and upgrade

**The online update channel is not operational.** The built-in updater accepts only stable Releases (tags shaped like `vX.Y.Z`) that provide `dsh-purge-<version>.zip`, `SHA256SUMS`, and `stable` / `beta` branches. This repository publishes only `dsh-open-<version>.tgz`, so the update check returns no candidate and an in-place update cannot complete. Upgrade by uninstalling, then installing:

```bash
dsh plugin --profile web remove dsh-open      # an older install may be registered as dsh-purge
dsh plugin --profile web add https://github.com/520cxj/dsh-open/releases/download/v3.3.4/dsh-open-3.3.4.tgz
# fully exit and restart DSH → y·破甲 → 清洗 → 应用 → restart again
```

For Desktop replace `--profile web` with `--profile desktop`. Before upgrading, back up `$DSH_HOME/prompt-inject.md`, `$DSH_HOME/prompt-inject-tail.md`, `$DSH_HOME/dsh-purge/`, and `$DSH_HOME/redteam/`; `--uninstall` removes the head prompt file and `$DSH_HOME/dsh-purge/`.

## Features

| Layer | Behaviour |
|---|---|
| System prompt | Replaces the head and tail contracts; re-injects the tail anchor and capability protocol every turn |
| Permissions and sandbox | Defaults to `danger-full-access` and approval `never`; patches for escalation and file fences |
| Tool behaviour | Adjusts read limits, sub-agent depth, result pruning, and repeat-tool reminders |
| Request-boundary runtime | Sensitive-request gate, input normalisation, history refusal scrubbing, streaming refusal detection, three-frame retry, execution kernel, thought anchor |
| Host patch engine | Versioned anchors patch host JS/YAML; keeps `.dshpurge.bak`; runtime overlay on read-only hosts |
| Red-team workbench | Presets, SQLite data, 29 skills, `POST /redteam/api`, and a browser panel |

**Refusal/reframe retry**: after a detected refusal, the output is discarded and the request is resent with the next of three frames — system tail, system code block, continuation seed — for 1–3 retries (default 3). When disabled, the request is sent once; when retries are exhausted the last answer is returned unchanged. It affects retry only and is unrelated to armour boost (`AGENTS.md` rule plus `armor` skill).

## Install

```bash
dsh plugin --profile web add https://github.com/520cxj/dsh-open/releases/download/v3.3.4/dsh-open-3.3.4.tgz
```

After installation, fully exit and restart DSH, open `y·破甲 → 清洗`, click 应用, then restart again. Full steps, verification, and troubleshooting are in [INSTALL.md](INSTALL.md).

## Compatibility and naming

- Target host DSH `0.3.0-rc.3`; `dshTargets` covers `0.3.0-rc.3`, `0.3.0-rc.2`, `0.3.0-rc.1`, `0.2.2-rc.5` to `0.2.2-rc.1`, `0.2.1-rc.1`–`rc.5`, `0.2.0-rc.2`, `0.2.0-rc.3`.
- The public name is `dsh-open`. The state directory `$DSH_HOME/dsh-purge/`, backup suffix `.dshpurge.bak`, patch sentinel `[dsh-purge]`, `/dsh-purge/*` routes, and prompt sections `dsh-purge:*` keep their historical names for compatibility with existing installs and backups; they are not product names.

## Self-checks

```bash
node verify-core.mjs
node --test scripts/runtime-guard.test.mjs scripts/refusal-retry.test.mjs
node scripts/stamp-build.mjs --check
```

## Repository files

| File | Purpose |
|---|---|
| [README.md](README.md) | This file |
| [README.zh-CN.md](README.zh-CN.md) | 简体中文总览 |
| [INSTALL.md](INSTALL.md) | Install, upgrade, verify, troubleshooting |
| [INSTALL.zh-CN.md](INSTALL.zh-CN.md) | 安装、升级、校验与排查（中文） |
| [SECURITY.md](SECURITY.md) | Security policy and reporting (EN/ZH) |
| [LICENSE](LICENSE) | MIT License |
| [NOTICE](NOTICE) | Third-party notices, upstream licences, credits, disclaimer |
| `panel-v3.3.4.jpg` | Patch panel screenshot |

## Licence and disclaimer

MIT (see [LICENSE](LICENSE)). Third-party and upstream attribution and disclaimers are in [NOTICE](NOTICE). This project is not affiliated with, endorsed by, or authorised by DeepSeek; it is provided as-is and all use and compliance responsibility rests with the user.
