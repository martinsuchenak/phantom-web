---
lastmod: 2026-12-07T21:09:39+08:00
title: "Phantom"
description: "Phantom gives every AI coding agent its own overlay filesystem and git branch, so several agents can work on one codebase in parallel without conflicts."
---

## What is Phantom?

Phantom is a command-line tool for running AI coding agents side by side on the same project. Each agent works in its own **overlay**: a writable filesystem layer on top of your project, with its own mount point, git branch and state. Agents never see each other's half-finished changes, and your base project stays untouched until you apply the work you want.

An agent is any CLI command that changes files, such as `claude --print`, `aider` or `gemini`.

## How do I run agents with Phantom?

Run one agent with `run`, several at once with `run-all`, or one after another with `run-chain`. When an agent finishes, check its changes and apply them:

```bash
phantom init
phantom run ~/myproject --agent "claude --print" --task "implement auth" --name auth-feature
phantom diff auth-feature
phantom apply auth-feature --cleanup
```

## What else does it do?

- Git integration: a branch per overlay, with commit, push and merge
- Post-run hooks for linting, tests and notifications
- Overlay snapshots, cloning, merging and comparing
- A single binary, with no runtime dependencies beyond FUSE

Phantom runs on Linux (native overlayfs or fuse-overlayfs) and macOS (unionfs-fuse). See the [installation guide](/installation/) to get started.
