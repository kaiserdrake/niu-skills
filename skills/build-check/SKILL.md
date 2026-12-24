---
id: skill-build-check
slug: /build-check
name: Compile, Build, Typecheck & Test
description: Run the project's typecheck, build and tests, and report the results.
version: 1.1.0
role: bash-build
domains:
  - WORK
  - PERSONAL
  - EXTRAS
required_mcps:
  - herdr-core
enabled: true
updated_at: 2026-12-24T02:33:22.581Z
---

Verify that the current project compiles, builds, typechecks and passes its tests. (1) Find the project's own commands in vault memory. If not existing, check the repository README.md or DEVNOTES.md, then package.json scripts, Makefile, Cargo.toml, go.mod or pyproject.toml. Do not invent commands for a step the project does not define. (2) Delegate the run with `role: "bash-build"`, in this order: typecheck or compile, build, tests. Continue after a failed step unless a later step depends on it. (3) Do not install or upgrade dependencies, edit source files, stage or commit. If a build would overwrite files that a running service is serving, say so and ask first. (4) Report each step as passed, failed or not defined, with the exact command, and the key error lines with file:line for failures. (5) If something failed, propose a fix and wait for approval.
