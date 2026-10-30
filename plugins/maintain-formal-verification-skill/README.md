# maintain-formal-verification-skill

Bring a project's formal verification back in line with the code after the code changes: find the commits that touched verified code, update the model, harness, or properties to describe the code as it is now, rerun, and say whether each failure is drift in the verification or a bug in the code. Use for "is the model still true to the code", or after merges and refactors that touched verified code without rechecking it.

## Install

```bash
bunx skills@latest add petalas/skills --skill maintain-formal-verification-skill -g -y
```

## Usage

```text
Use $maintain-formal-verification-skill for this task.
```

This plugin adapts material from pstack. The installed skill includes the full upstream notice and exact provenance.
