<img src="https://raw.githubusercontent.com/danmackenz/foldero/main/brand/foldero-wordmark.png" alt="Foldero" width="280" align="left">
<br clear="left">

# Foldero

[![Version](https://img.shields.io/badge/version-2.1.3-4C8EFF?style=flat-square)](https://github.com/danmackenz/foldero/blob/main/CHANGELOG.md)
[![License](https://img.shields.io/badge/license-MIT-B98EFF?style=flat-square)](https://github.com/danmackenz/foldero/blob/main/LICENSE)
[![Platform](https://img.shields.io/badge/macOS-tested-12141A?style=flat-square)](https://github.com/danmackenz/foldero)

**A general-purpose folder-organisation plugin for Claude Code and Cowork.**

Foldero is a portable, gated folder-organisation suite — 20 skills, an orchestrator conductor sub-agent, and 14 shared reference docs — that adapts to whatever folder tree you point it at: a chaotic Downloads folder, a full Documents root, a shared drive, or an external backup disk.

## Why Foldero exists

Most folder-cleanup tools either delete things they shouldn't, guess at categorisation with no way to check their confidence, or can't be trusted with anything sensitive. Foldero is built around the opposite defaults: nothing is ever deleted, nothing is ever opened to "understand" it, and anything the system isn't confident about gets routed for your review instead of guessed into place.

These defaults aren't configuration options — they're enforced structurally by the orchestration layer that routes every request. See **[Architecture & Safety Model](Architecture-and-Safety-Model)** for exactly how that works under the hood.

## Start here

- **[Quickstart](https://github.com/danmackenz/foldero#quickstart)** — install, run `/organisation-setup`, then run `/foldero`
- **[All 20 skills](https://github.com/danmackenz/foldero#the-twenty-skills)** — the router, the audit/plan/execute trio, ten standalone mutating skills, and six read-only helpers
- **[Privacy & safety rules](https://github.com/danmackenz/foldero#privacy-and-safety)** — read these before trusting Foldero with anything you care about
- **[Architecture & Safety Model](Architecture-and-Safety-Model)** — how the orchestration and safety guarantees actually work

## The six guarantees

Every skill in Foldero operates under the same six rules, without exception:

| # | Guarantee | What it means |
|---|---|---|
| 1 | **Never deletes** | Junk goes to `REVIEW-TRASH`, confirmed junk to `CONFIRMED-TRASH`. No skill ever runs `rm`. |
| 2 | **Never opens contents** | Classification is by name, extension, and structure only — never by reading what's inside a file. |
| 3 | **90% confidence to file** | Anything less confident lands in `REVIEW-SORT` with a one-line reason, never guessed into place. |
| 4 | **Atomic units move whole** | Repos, app packages, and self-contained folders are never split or restructured internally. |
| 5 | **Every move is verified** | Source gone, destination present — checked after every single operation, not assumed. |
| 6 | **Run-lock, always logged** | Concurrent runs are blocked; every mutating pass writes a dated report to `LOGS`. |

## Installing

The recommended path is via Claude Desktop's marketplace flow, since this repo ships its own `.claude-plugin/marketplace.json`:

1. Claude Desktop → Settings → Plugins → Add → Add Marketplace → Add from a repository
2. Paste `https://github.com/danmackenz/foldero`
3. Toggle "Sync automatically" on, then click Sync
4. Install **foldero** from the marketplace list

A manual/local install path is also documented in the [README](https://github.com/danmackenz/foldero#readme) for environments not using Claude Desktop's marketplace flow.

## Project status

Foldero is under active development. Version history and detailed release notes are in [CHANGELOG.md](https://github.com/danmackenz/foldero/blob/main/CHANGELOG.md). Issues and feature requests are welcome via the [Issues tab](https://github.com/danmackenz/foldero/issues).

## License

MIT.