# Foldero

**A general-purpose folder-organisation plugin for Claude Code and Cowork.**

Foldero is a portable, gated folder-organisation suite — 20 skills, an orchestrator conductor sub-agent, and 14 shared reference docs — that adapts to whatever folder tree you point it at: a chaotic Downloads folder, a full Documents root, a shared drive, or an external backup disk.

## Why Foldero exists

Most folder-cleanup tools either delete things they shouldn't, guess at categorisation with no way to check their confidence, or can't be trusted with anything sensitive. Foldero is built around the opposite defaults: nothing is ever deleted, nothing is ever opened to "understand" it, and anything the system isn't confident about gets routed for your review instead of guessed into place.

## Start here

- **[Quickstart](https://github.com/danmackenz/foldero#quickstart)** — install, run `/organisation-setup`, then run `/foldero`
- **[All 20 skills](https://github.com/danmackenz/foldero#the-twenty-skills)** — the router, the audit/plan/execute trio, ten standalone mutating skills, and six read-only helpers
- **[Privacy & safety rules](https://github.com/danmackenz/foldero#privacy-and-safety)** — read these before trusting Foldero with anything you care about

## The six guarantees

Every skill in Foldero operates under the same six rules, without exception:

1. **Never deletes** — junk goes to `REVIEW-TRASH`, confirmed junk to `CONFIRMED-TRASH`. No skill ever runs `rm`.
2. **Never opens contents** — classification is by name, extension, and structure only, never by reading what's inside a file.
3. **90% confidence to file** — anything less confident lands in `REVIEW-SORT` with a one-line reason, never guessed into place.
4. **Atomic units move whole** — repos, app packages, and self-contained folders are never split or restructured internally.
5. **Every move is verified** — source gone, destination present, checked after every single operation, not assumed.
6. **Run-lock, always logged** — concurrent runs are blocked; every mutating pass writes a dated report to `LOGS`.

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
