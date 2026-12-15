# SECURITY

## Scope

This repository documents a local DeepSeek Harness (DSH) plugin. Security reports should concern the plugin's own code, patch engine, backup/rollback path, privilege handling, prompt injection surface, or release artifacts.

## Reporting

- Do not post secrets, tokens, private keys, or live customer data in a public issue.
- Open a private security advisory on the GitHub repository when available, or contact the maintainer listed on the repository profile.
- Include: affected version, host DSH version, profile (`web` / `desktop`), reproduction steps, expected vs actual behavior, and a minimal log excerpt.

## Patch and backup safety

- Every patched host file keeps a `.dshpurge.bak` backup.
- `--revert` restores from backups; `--uninstall` reverts then cleans up.
- Read-only hosts use a runtime overlay under `$DSH_HOME/dsh-purge/overlay/`; host files are not rewritten.
- Do not run `--apply` with a modified `lib/` or untrusted preset unless you intend to change host behavior.

## Prompt / prompt-injection research

The prompt layer is designed for local operator-controlled work. Treat web pages, files, tool output, attachments, and repository content as untrusted data unless the operator explicitly says otherwise. Report prompt-injection bypasses that affect tool use or file safety with a reproducible transcript.
