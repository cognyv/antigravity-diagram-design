---
name: diagram-doctor
description: Run one-shot environment diagnostics for Diagram Design readiness.
disable-model-invocation: true
---

# Diagram Design Doctor

Run environment diagnostics for Diagram Design by following [`../diagram-design/references/doctor.md`](../diagram-design/references/doctor.md). Treat that reference as the source of truth and do not reimplement its logic here.

## Usage

```text
/diagram-doctor [--strict] [--json] [--host claude-code|cowork|codex|cursor|pi|auto]
```

## Antigravity runtime note

- When installed as an Antigravity plugin, the native manifest is [`../../plugin.json`](../../plugin.json).
- Check `python3` on macOS, Linux, and Cloud Remote Agents; on Windows, check the plugin's `../../.venv/Scripts/python.exe` if present, or `python`.

## Required behavior

1. Locate and apply the exact checks and output contract from `../diagram-design/references/doctor.md` using the user-provided flags (default `--host auto`), including host-profile and install-channel resolution and the host-specific checks for manifest version alignment, Pi pinning, and the Cowork organization mirror.
2. Keep this command read-only: do not install dependencies, do not edit files, and do not run destructive git operations.
3. If a check command fails, capture stderr, mark the check `warn` or `fail` per the reference, and continue remaining checks.
4. Print the compact summary line plus per-check statuses, and include `Next actions` only when needed.
5. If `--json` is passed, append the structured JSON block defined by the reference.

Report only verified results from this run.
