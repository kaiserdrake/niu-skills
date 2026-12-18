---
id: skill-98fa74
slug: /git-stage
name: Safe Git Stage & Security Audit
description: ""
version: 1.0.0
role: git-ops
domains:
  - WORK
  - PERSONAL
  - EXTRAS
required_mcps:
  - herdr-core
enabled: true
updated_at: 2026-12-18T13:59:22.335Z
---

Review all modified and untracked files for security issues and secret leaks, then stage only the safe files using routed subagents: (1) Inspect `git status --short` and diffs. (2) Delegate a read-only audit with `role: "security-audit"` to scan diffs and untracked files for API keys, tokens, credentials, private keys, dotenv/local config overrides (`config/workspaces.json`, `config/mcps.json`), stray dirs, or WORK/PERSONAL leaks. (3) Wait for the audit report and exclude any flagged files. (4) Delegate staging with `role: "git-ops"` to `git add` only the approved files. (5) Summarize staged files, skipped/flagged files, and audit verdict.
