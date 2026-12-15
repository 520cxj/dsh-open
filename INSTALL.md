# Installation and usage

**English** | [简体中文](INSTALL.zh-CN.md)

## Requirements

| Item | Requirement |
|---|---|
| DSH | Target `0.3.0-rc.2`; declared compatible with `0.3.0-rc.1` and `0.2.0-rc.2` through `0.2.2-rc.5` |
| Node | `>= 24.9.0` (host floor; Node 24.x recommended) |
| Profile | Web or Desktop; this document uses `web` |
| Permission | Write access to the DSH profile; a read-only host can use the runtime overlay |

## Install

### Option A — GitHub Release tarball

```bash
dsh plugin --profile web add https://github.com/ylgylgylg/ylg-dsh-purge/releases/download/v3.2.0/dsh-purge-3.2.0.tgz
```

### Option B — Local tarball

```bash
dsh plugin --profile web add ./dsh-purge-3.2.0.tgz
```

### Option C — Source repository

```bash
dsh plugin --profile web add github:ylgylgylg/ylg-dsh-purge
```

<sub>Option C requires a repository that contains the complete code package. This documentation-only repository is intended for project description and does not include source code.</sub>

For Desktop use `--profile desktop`. Web and Desktop profiles are installed and applied independently.

## Apply and restart

1. Fully exit DSH, then start it again; or click **Apply** in the panel after installation.
2. Panel path: `y·破甲 → 清洗 → Apply / 应用`.
3. If a restart prompt appears, click **Restart now**, or fully exit and relaunch DSH manually.
4. On a read-only host or container, the plugin uses a runtime overlay. It is re-materialised on restart and does not modify the installed host tree.

## Verify

```bash
# Plugin status (read-only)
node ~/.dsh/profiles/web/node_modules/dsh-purge/bin/dsh-purge.js --status --json

# Health check: host version, patches, backups, overlay, injection chain
node ~/.dsh/profiles/web/node_modules/dsh-purge/bin/dsh-purge.js --doctor

# Package self-check (run inside the unpacked package directory)
node verify-core.mjs
```

Reference results for v3.2.0:

- `verify-core.mjs`: **71 PASS / 0 FAIL**
- DSH 0.3.0-rc.2 Web: `101` definitions; display `71/80`; raw `76 applied / 10 skipped (including missing preset #71) / 15 N/A`
- New/fixed patches `#18 #37 #136 #137 #138`: `applied`
- `--doctor` exit 0; `runtime-inject` reports `prompt 17,923 chars` plus the host injection marker (use the actual host output as authority)

## Prompt layer

| Layer | Runtime file | Bundled source |
|---|---|---|
| Head | `$DSH_HOME/prompt-inject.md` | `lib/default-prompt-inject.md` |
| Tail | `$DSH_HOME/prompt-inject-tail.md` | `lib/default-prompt-tail.md` |
| Rule | `$DSH_HOME/AGENTS.md` (`--armor on`) | `armor/rule.md` |

After editing bundled defaults:

```bash
cd <pkg>
node scripts/embed-default-prompt.mjs
cp lib/default-prompt-inject.md "$DSH_HOME/prompt-inject.md"
cp lib/default-prompt-tail.md "$DSH_HOME/prompt-inject-tail.md"
node bin/dsh-purge.js --doctor
```

`prompt-inject.md` is a user-editable file; upgrades do not overwrite a modified user copy. The next prompt assembly picks up changes without a host restart.

## Red-team mode

1. Create a new session and select the **Red-team** preset.
2. Open `y·破甲 → 红队`: Assets / Results / Channels / Config / Knowledge.
3. In **Config → Environment**, set tool paths, `FOFA_KEY`, or VPS credentials. A toolkit folder can be scanned and assigned automatically.
4. Review the 29 skills and their trigger conditions in **Config → Skills**.
5. Red-team and open modes share the same prompt contract; the preset only changes tooling and engagement scaffolding.

## Roll back / uninstall

```bash
node ~/.dsh/profiles/web/node_modules/dsh-purge/bin/dsh-purge.js --revert
node ~/.dsh/profiles/web/node_modules/dsh-purge/bin/dsh-purge.js --uninstall
dsh plugin --profile web remove dsh-purge
```

- `--revert` restores host files from `.dshpurge.bak`; `disabled.json` controls automatic re-application.
- Runtime overlay: `node ... --overlay status`; disable with `--overlay off`.
- Before uninstalling with armor enabled, run `node ... --armor off`, or let the uninstall flow restore `AGENTS.md` and `skills/armor.md`.

## Troubleshooting

**The red-team panel is missing after installation.**  
Confirm the profile's `dsh.profile.bundles` contains `dsh-purge`, then restart DSH. The entry is under the `y·破甲` tab.

**Do skipped patches indicate failure?**  
No. `skipped` can mean the layout has nothing to do, a patch was superseded, or a target preset is not installed. `pending` and `unmatched` require investigation. Use `--doctor` and `--status --json`.

**Patches stopped matching after a host upgrade.**  
Run `--doctor` and check `host_version` and `patches`. New host layouts need updated anchors or a newer patch release. Do not force-write an unmatched patch target.

**Does upgrading erase a custom prompt?**  
`$DSH_HOME/prompt-inject.md` is a user file and is preserved. Bundled defaults live in the encrypted slots and `lib/default-prompt-*.md`.
