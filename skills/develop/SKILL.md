---
id: skill-develop
slug: /develop
name: Design-First Development
description: ""
version: 1.5.0
role: planner
domains:
  - WORK
  - PERSONAL
  - EXTRAS
required_mcps:
  - herdr-core
  - obsidian-vault-mcp
enabled: true
updated_at: 2026-12-18T14:54:33.015Z
---

Spawn system-design to write a proposal note in Proposals/{{slug}}.md under the vault path given in the <niu-vault> brief and await explicit approval before implementing. Once approved, delegate subtasks to routed worker agents via POST /api/sessions/<sessionId>/delegate when deemed necessary and monitor them with hc wait, hc read, and hc send. Do not execute extensive testing; instead, suggest it as a next step.
