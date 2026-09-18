<p align="center">
  <img src="https://raw.githubusercontent.com/danmackenz/foldero/main/brand/foldero-wordmark.png" alt="Foldero" width="280">
</p>

# Architecture & Safety Model

Foldero isn't a flat list of file-moving scripts — it's an agentically orchestrated system. This page explains how the pieces fit together and why the safety guarantees are enforced structurally, not just promised in prose.

## How orchestration works

A single router skill, `/foldero`, is the entry point for most requests. It doesn't do the file work itself — it reads what you're asking for and decides which skill (or sequence of skills) should handle it:

- **Simple, single-purpose requests** route directly to one standalone skill (e.g. `/folder-dedupe`, `/folder-tag`).
- **Full reorganisation requests** get chained through the **audit → plan → execute** trio: `folder-audit` builds a read-only picture of what's there, `folder-plan` proposes a categorisation with confidence scores, and `folder-execute` only then performs verified moves — each stage's output becomes the next stage's input, and you can stop the chain after any stage.
- **Multi-skill requests** (e.g. "clean this up and also check for duplicates") are coordinated by the `orchestrator-conductor` sub-agent, which sequences multiple skills against a shared run-lock so they don't collide with each other mid-operation.

This means the "intelligence" in Foldero is in the routing and sequencing decisions, not in any single skill trying to do everything. Each skill stays narrow and auditable; the orchestration layer is what makes that feel like one coherent product.

## The six structural guarantees

These aren't configuration options — they're enforced in every mutating skill's logic, with no override path:

| Guarantee | What it means in practice |
|---|---|
| **Never deletes** | Junk goes to `REVIEW-TRASH`, confirmed junk to `CONFIRMED-TRASH`. No skill ever calls `rm`. |
| **Never opens contents** | Classification is by filename, extension, and folder structure only — never by reading what's inside a file. |
| **90% confidence to file** | Anything below that threshold lands in `REVIEW-SORT` with a one-line reason, rather than being guessed into place. |
| **Atomic units move whole** | Git repos, app packages, and self-contained project folders are never split or restructured internally. |
| **Every move is verified** | Source-gone and destination-present are both checked after every single file operation — never assumed to have succeeded. |
| **Run-lock, always logged** | Concurrent runs are blocked at the lock level; every mutating pass writes a dated report to `LOGS/`. |

## Why this matters before you install

Foldero is designed to be trusted with folders you can't easily reconstruct — a decade of photography exports, a shared team drive, a backup disk. The architecture above exists specifically so that trust doesn't have to be blind: every claim on this page is something you can verify by reading a skill's `SKILL.md` directly, since nothing here depends on a hidden step.

See the [Home](Home) page for installation and quickstart, or the main [README](https://github.com/danmackenz/foldero#readme) for full skill-by-skill documentation.

<p align="center">
  <img src="https://raw.githubusercontent.com/danmackenz/foldero/main/brand/foldero-icon.png" alt="Foldero icon" width="48">
</p>