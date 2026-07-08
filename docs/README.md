# sitrep-games — Documentation

Living documentation for the **`Vpirate12/sitrep-games`** repository ("Repo for public game plugins"),
part of the **Sitrep** family of projects.

> **Status at time of writing (2026-07-08):** This repository is a freshly-created
> **skeleton**. Its only committed content is a `CLAUDE.md` describing an automated
> bug-triage workflow. No game plugins, source code, or build tooling have been added
> yet. These docs describe what exists today and are meant to grow with the code.

## Index

| Doc | What it covers |
| --- | --- |
| [OVERVIEW.md](./OVERVIEW.md) | What this repo is, its purpose, intended tech, how to build/run/test (once code exists), directory map, current status. |
| [ARCHITECTURE.md](./ARCHITECTURE.md) | Intended structure of a plugins repo, key flows, external integrations, and how `sitrep-games` relates to the other Sitrep repos. |
| [TROUBLESHOOTING.md](./TROUBLESHOOTING.md) | Dated bug-hunt findings and a standing entry template. |
| [FAQ.md](./FAQ.md) | Questions a new contributor would ask on day one. |

## Living-docs convention

These documents are **living documentation**. They are part of the codebase, not a
one-time snapshot.

1. **Docs change with the code.** Any change to structure, tooling, build/run/test
   commands, integrations, or behavior updates the relevant doc **in the same commit or
   PR** as the code change. A PR that changes how the project is built or run without
   touching docs is incomplete.
2. **Ground everything in reality.** Every command, path, and claim should be traceable
   to something actually in the repo (or explicitly flagged as "planned / not yet
   present"). Do not document aspirational features as if they exist.
3. **TROUBLESHOOTING is append-mostly.** Each entry is dated and uses a fixed shape:
   - **Symptom** — what you observe.
   - **Root cause** — why it happens (or "under investigation").
   - **Remedy** — the fix or current workaround.
   - **Status** — one of `Open`, `Monitoring`, `Resolved`.
   Resolved entries are **kept, not deleted** — the history is part of the value. Mark
   them `Resolved` and note the fixing commit/PR when known.
4. **Prefer honesty over volume.** If something can't be verified, say so. "Not yet
   present" and "unable to confirm" are acceptable and preferred over invention.

## Reporting a bug

Per the repo's `CLAUDE.md`, open a GitHub issue and label it **`bug`**. An automated
bug-triage session picks up unassigned `bug` issues on its next scheduled run, labels
them `claude-working`, investigates, and opens a fixing PR. See `../CLAUDE.md` for the
full workflow.
