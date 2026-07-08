# Architecture

> **Scope note:** This repository currently has **no application code** — only a
> `CLAUDE.md` and this `docs/` set. There is no runtime architecture to reverse-engineer
> yet. This document therefore records (a) the verifiable facts about the repo, (b) how it
> relates to the other Sitrep repositories, and (c) a proposed structure for when plugin
> code lands. Sections marked **Planned** are recommendations, not descriptions of
> existing code, and must be reconciled with reality once the first plugin is committed.

## What exists today

| Fact | Value | Source |
| --- | --- | --- |
| Repository | `Vpirate12/sitrep-games` | GitHub |
| Description | "Repo for public game plugins" | GitHub repo metadata |
| Visibility | **Public** | GitHub repo metadata |
| Default branch | `main` | GitHub repo metadata |
| Committed files | `CLAUDE.md` only (before this docs set) | `git ls-files` |
| Issues/Wiki | Both enabled; no issues open | GitHub repo metadata |
| First commit | `eb28761`, 2026-07-03, by `Vpirate12` | `git log` |

There are **no modules, layers, services, or dependencies** in the repo yet. The single
committed file, `CLAUDE.md`, is process documentation (an automated bug-triage loop), not
part of any product.

## The `CLAUDE.md` workflow (the one real "flow" present)

The only behavior currently described in-repo is the automated bug-triage loop in the
root `CLAUDE.md`:

1. A human opens a GitHub issue and labels it `bug`.
2. On its next scheduled run (~every 5 hours, aligned to the maintainer's usage-reset
   window), an automated "bug-smashing" session picks up any open `bug` issue not already
   labeled `claude-working`.
3. It labels the issue `claude-working`, comments that it has picked it up, and
   investigates.
4. It implements a fix on a `claude/…` branch and opens a PR against the default branch
   with `Fixes #<n>` so merging auto-closes the issue.
5. It comments on the issue with a summary and the PR link, then watches the PR through CI
   and review until mergeable.

This is a **maintenance/automation flow**, not product architecture. It applies to
whatever code eventually lands here.

## Relationship to the other Sitrep repositories

`sitrep-games` is one repo in a multi-repo **Sitrep** product. The family, as observed on
GitHub under the `Vpirate12` account:

| Repo | Language | Visibility | Description / role (as stated on GitHub) |
| --- | --- | --- | --- |
| `sitrep` | TypeScript | Private | Core application. Default branch `dev`; the most active repo (had ~15 open issues, largest size). Treat as the **product core**. |
| `sitrep-site` | Astro | Private | Marketing / web site. |
| `sitrep-site-cloudflare` | Astro | Private | Cloudflare-targeted variant/deployment of the site. |
| `Sitrep-Android-app` | (n/a yet) | Private | "Android app for Sitrep" — mobile client. |
| `Sitrep-Maintenance-Bridge` | TypeScript | Private | "NALCOMIS and OOMA integration into Toughbooks" — an integration bridge. |
| **`sitrep-games`** | (none yet) | **Public** | **"Repo for public game plugins"** — this repo. |

Observations that are safe to draw:

- **"Sitrep"** is the standard military term **SITREP = "Situation Report."** The
  `Sitrep-Maintenance-Bridge` description ("NALCOMIS and OOMA integration into
  Toughbooks") points to a **naval / military aviation maintenance and logistics** domain:
  NALCOMIS and OOMA are U.S. Naval Aviation maintenance information systems, and
  "Toughbooks" are the rugged field laptops used there. So the Sitrep product family
  appears to sit in that operational/reporting space.
- `sitrep` is the **core**; the `-site` repos are its **web presence**; the Android app is
  a **client**; the Maintenance-Bridge is an **external-system integration**.
- **`sitrep-games` is the family's public surface for "game plugins."** It is the only
  public repo, which strongly implies it is intended to hold artifacts that are safe (and
  meant) to be shared openly, kept deliberately separate from the private core.

What is **not** yet determinable from the repo:

- Whether "game plugins" plug into `sitrep` (the core) directly, into a specific game
  engine, or into some third-party game — the plugin **host** is undefined here.
- The plugin format, packaging, or distribution mechanism.
- Whether `sitrep-games` will depend on any private sibling repo. As a public repo it
  **should not** vendor private code or secrets from the siblings — see design decisions.

Do not over-interpret these gaps. Confirm against the first real plugin commit and update
this section.

## Planned structure (recommendation, not current state)

When plugin code is added, a conventional layout for a public "plugins" monorepo would be:

```
sitrep-games/
├── plugins/            # one folder per plugin
│   └── <plugin-name>/
│       ├── <manifest>  # plugin metadata / entry point
│       └── src/
├── shared/ (or packages/) # code shared across plugins, if any
├── docs/               # this documentation set
└── <build/CI config>   # package manifest, lockfile, CI workflow
```

Adopt whatever the first real plugin dictates; the point is to keep each plugin
self-contained and documented, and to keep this map in sync.

## Design decisions & principles (for a public plugins repo)

These are guidelines appropriate to what this repo is, to be validated as code arrives:

- **Public-safe by construction.** Because the repo is public, it must never contain
  secrets, credentials, private endpoints, or code copied from the private siblings.
  Anything sensitive belongs in a private repo.
- **Self-contained plugins.** Each plugin should stand on its own so it can be understood,
  built, and (if applicable) distributed independently.
- **Follow the family where sensible.** TypeScript is the dominant language in the Sitrep
  family; matching it (if the plugin host allows) reduces cognitive load — but only if the
  actual plugin target supports it. Verify, don't assume.

## Fragile points / risks

- **Empty repo, undefined contract.** With no code and no defined plugin format, any
  early documentation (including the "Planned" sections above) can drift from what is
  actually built. First real commit wins — reconcile immediately.
- **Public/private boundary.** The biggest ongoing risk for this specific repo is
  **accidentally leaking private material** (secrets, private URLs, sibling source) into a
  public repo. Every contribution should be reviewed with that in mind.
- **Stale process reference.** `CLAUDE.md` references a working branch
  (`claude/bug-triage-workflow-kkqq1k`) that does not currently exist on the remote; it is
  created on demand by the automation. Harmless, but noted in
  [TROUBLESHOOTING.md](./TROUBLESHOOTING.md).
