# Overview

## What this is

**`Vpirate12/sitrep-games`** is a **public** GitHub repository whose stated purpose (its
GitHub description) is:

> **"Repo for public game plugins"**

It belongs to the **Sitrep** family of repositories (see
[ARCHITECTURE.md](./ARCHITECTURE.md) for the family map). Of that family, `sitrep-games`
is the **only public repo** — the siblings (`sitrep`, `sitrep-site`,
`sitrep-site-cloudflare`, `Sitrep-Android-app`, `Sitrep-Maintenance-Bridge`) are all
private. That visibility split is consistent with its role: a place to publish
**game plugins** that can be shared openly, separate from the private core product.

### Honest current state

As of **2026-07-08**, this repo is a **skeleton**. It contains exactly one committed file:

- `CLAUDE.md` — documents an automated "bug-smashing" / bug-triage workflow (open a
  `bug`-labeled issue → an automated session picks it up → fixes it on a branch → opens
  a PR). It does **not** describe the game plugins themselves.

There is **no** source code, no `package.json`/build manifest, no plugin files, no CI
configuration, and no README at the repo root yet. The GitHub-reported repository size is
0 KB. This documentation set is the first substantial content added.

Everything below about "how to build/run/test" is therefore **forward-looking**: it
records what is present today and flags what is not yet present, rather than inventing
commands that don't exist.

## Purpose

Based on the repository description and its position in the Sitrep family:

- **Hold public, shareable "game plugins."** The intent is a home for plugin content that
  extends or integrates with the Sitrep product and can be distributed publicly.
- **Keep public artifacts separate from private code.** By isolating plugins in a public
  repo, the private core (`sitrep`) and its clients can stay closed while plugin content
  is open.

The exact plugin format, host application, and packaging are **not yet defined in the
repo** and should be treated as open questions until code lands. Do not assume a specific
engine or runtime — verify against the first real plugin commit.

## Tech stack

- **Present today:** Markdown documentation only. No language toolchain is committed.
- **Family context (for reference, not a commitment here):** The core `sitrep` repo and
  `Sitrep-Maintenance-Bridge` are **TypeScript**; `sitrep-site` and
  `sitrep-site-cloudflare` are **Astro**. If `sitrep-games` follows the family, TypeScript
  is the most likely choice, but **this is not confirmed** for this repo.

Update this section the moment a build manifest (e.g. `package.json`, `pyproject.toml`, a
Gradle file, etc.) is committed — the manifest, not this note, becomes the source of truth.

## Build / run / test

There is **no build, run, or test tooling in the repo yet**, so there are no real commands
to document. The only "operations" available today are documentation and git hygiene:

```bash
# Clone
git clone https://github.com/Vpirate12/sitrep-games
cd sitrep-games

# Read the docs
less docs/OVERVIEW.md

# There is currently NO build/test/lint step — none is configured.
# When one is added, replace this block with the real commands and keep it in sync.
```

**When tooling is added**, document the actual commands here (install, build, test, lint,
package/publish a plugin) exactly as they appear in the committed config, and update in the
same PR that introduces them.

## Directory map

```
sitrep-games/
├── CLAUDE.md          # Automated bug-triage workflow doc (the only pre-existing file)
└── docs/              # This documentation set (added by the docs-maintenance task)
    ├── README.md        # Index + living-docs convention
    ├── OVERVIEW.md      # This file
    ├── ARCHITECTURE.md  # Structure, flows, Sitrep-family relationship
    ├── TROUBLESHOOTING.md # Dated bug-hunt findings + template
    └── FAQ.md           # New-contributor questions
```

No other directories exist yet. As plugin content is added (for example a `plugins/`
directory, per-plugin folders, shared libraries, or build config), extend this map and
describe each new area in [ARCHITECTURE.md](./ARCHITECTURE.md).

## Current status

- **Visibility:** Public.
- **Default branch:** `main`.
- **Created:** 2026-06-25. **First and only commit:** 2026-07-03 (`eb28761`,
  "Document automated bug-triage workflow in CLAUDE.md", by Aaron Hensley / `Vpirate12`).
- **Open issues / PRs:** none at time of writing.
- **Content:** `CLAUDE.md` plus this `docs/` set. **No plugins or code yet.**
- **Maturity:** Pre-implementation skeleton — the repo has been reserved and documented,
  but the game-plugin work itself has not started.
