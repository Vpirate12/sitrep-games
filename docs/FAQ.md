# FAQ

Answers to the questions a new contributor is most likely to ask on day one. Everything
here is grounded in the repository's actual current state (2026-07-08); where something is
not yet defined, that is said plainly.

### What is `sitrep-games`?

A **public** GitHub repository described on GitHub as **"Repo for public game plugins."**
It is part of the **Sitrep** family of projects. Right now it is a **skeleton**: the only
committed file is `CLAUDE.md` (an automated bug-triage workflow). There is no plugin code,
build tooling, or README at the root yet. See [OVERVIEW.md](./OVERVIEW.md).

### What are the "game plugins" it's for?

That is **not yet defined in the repo.** The description says "public game plugins," but no
plugin, plugin format, or host application has been committed, so the plugin target and
packaging are open questions. Don't assume a specific engine or runtime — wait for (or
be the author of) the first real plugin commit, then document it. See
[ARCHITECTURE.md](./ARCHITECTURE.md#planned-structure-recommendation-not-current-state).

### How do I build / run / test it?

You can't yet — there is no build, run, or test tooling in the repo. There is no
`package.json`, lockfile, linter config, test suite, or CI. The only real operations today
are `git clone` and reading these docs. When tooling is added, the real commands go in
[OVERVIEW.md → Build / run / test](./OVERVIEW.md#build--run--test), updated in the same PR
that introduces them.

### What language / tech stack does it use?

None is committed yet — only Markdown docs. For context, the wider Sitrep family uses
**TypeScript** (`sitrep`, `Sitrep-Maintenance-Bridge`) and **Astro** (`sitrep-site`,
`sitrep-site-cloudflare`). If `sitrep-games` follows the family it will likely be
TypeScript, but that is **not confirmed** for this repo.

### How does it fit with the other Sitrep repos?

"Sitrep" (military **SITREP** = "Situation Report") is a multi-repo product. The family:

- **`sitrep`** — the core application (TypeScript, private, most active).
- **`sitrep-site`** / **`sitrep-site-cloudflare`** — the web presence (Astro, private).
- **`Sitrep-Android-app`** — the mobile client (private).
- **`Sitrep-Maintenance-Bridge`** — "NALCOMIS and OOMA integration into Toughbooks"
  (TypeScript, private); this points to a **naval/military aviation maintenance** domain.
- **`sitrep-games`** (this repo) — the **only public** repo, the family's home for public
  game plugins.

The full table and reasoning are in
[ARCHITECTURE.md → Relationship to the other Sitrep repositories](./ARCHITECTURE.md#relationship-to-the-other-sitrep-repositories).
How the plugins connect to the core `sitrep` app is not yet determinable from the repo.

### It's public — is that intentional? Anything special I should watch for?

Yes, public is intentional: it is the family's public plugins surface, deliberately
separated from the private siblings. Because it's world-readable, **never commit secrets,
credentials, private URLs, or code copied from the private repos.** Review every
contribution with that in mind. (The only file committed so far, `CLAUDE.md`, is benign
workflow text — no secrets.)

### What state is the project in?

**Pre-implementation.** The repo was created 2026-06-25; its first and only commit
(2026-07-03) added `CLAUDE.md`. There are no open issues or PRs and no plugin code. It has
been reserved and documented, but the plugin work has not started. See
[OVERVIEW.md → Current status](./OVERVIEW.md#current-status).

### How do I report a bug or request a change?

Open a GitHub issue and label it **`bug`**. An automated bug-triage session picks up
unassigned `bug` issues on its next scheduled run (~every 5 hours), labels them
`claude-working`, investigates, and opens a fixing PR that closes the issue on merge. The
full workflow is in the root [`CLAUDE.md`](../CLAUDE.md).

### Where should I put documentation for new code I add?

In this `docs/` folder, updated **in the same PR as the code**. Add build/run/test commands
to [OVERVIEW.md](./OVERVIEW.md), structural changes to [ARCHITECTURE.md](./ARCHITECTURE.md),
and any problems you hit (with dates) to [TROUBLESHOOTING.md](./TROUBLESHOOTING.md). The
living-docs rules are in [README.md](./README.md#living-docs-convention).
