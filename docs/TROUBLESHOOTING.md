# Troubleshooting

Dated findings from hunting for problems in this repository, plus a standing template for
new entries. Each entry uses **Symptom / Root cause / Remedy / Status**. Statuses are
`Open`, `Monitoring`, or `Resolved`. **Resolved entries are kept**, not deleted.

## Bug hunt summary (2026-07-03)

A deliberate pass was made to build, run, lint, and test this repository and to look for
broken references, stale artifacts, `TODO`/`FIXME` markers, and bad paths.

**Result: no code-level bugs were found — because there is essentially nothing to run.**
The repository contains a single committed file (`CLAUDE.md`) and no source code, build
manifest, linter config, tests, or CI. There is genuinely nothing to compile or execute,
so "the build passes" and "the tests pass" are both vacuously true. The findings below are
therefore about repo state and documentation hygiene, not defects. This is recorded
honestly rather than padded with invented issues.

Checks performed:
- Listed all tracked files (`git ls-files`) → only `CLAUDE.md`.
- Listed working tree and all branches → no hidden files, no build artifacts,
  no `node_modules`, no stray logs.
- Reviewed `CLAUDE.md` for broken references.
- Confirmed there is no `package.json`, lockfile, or other build/test/lint config to run.

---

## Findings

### 2026-07-03 — No build/run/test tooling present
- **Symptom:** There is no way to build, run, lint, or test the project; no such commands
  exist.
- **Root cause:** The repo is a pre-implementation skeleton. Only `CLAUDE.md` is
  committed; no language toolchain, manifest, or CI has been added.
- **Remedy:** Expected for the current stage — not a defect. When the first plugin lands,
  add its build/test/lint config and document the real commands in
  [OVERVIEW.md](./OVERVIEW.md#build--run--test). No action needed until then.
- **Status:** Monitoring (informational; revisit when code is added).

### 2026-07-03 — `CLAUDE.md` references a branch that does not exist on the remote
- **Symptom:** `CLAUDE.md` states fixes are implemented on the
  `claude/bug-triage-workflow-kkqq1k` branch, but that branch is not present on `origin`
  (only `main` exists).
- **Root cause:** The named branch is created on demand by the automated bug-triage
  session; it does not need to pre-exist. The reference is descriptive of the automation's
  behavior, not a link that must resolve.
- **Remedy:** None required. If the automation later uses a different branch name, update
  the reference in `CLAUDE.md` so the doc stays accurate.
- **Status:** Monitoring.

### 2026-07-03 — Public repo in an otherwise-private family (leak risk)
- **Symptom:** `sitrep-games` is **public** while every sibling Sitrep repo is private.
  Contributions here are world-readable.
- **Root cause:** Intentional — this repo is the family's public surface for "public game
  plugins." The risk is that future commits could accidentally include secrets, private
  URLs, or code copied from private siblings.
- **Remedy:** Treat every contribution as public. Before committing plugin code, scan for
  credentials/tokens/private endpoints and never vendor private-sibling source. No issue
  exists today (the only committed file is benign workflow prose).
- **Status:** Monitoring (standing watch item, not an active bug).

---

## No confirmed defects

At the time of this pass there were **no broken builds, failing tests, broken links,
`TODO`/`FIXME` markers, or stale build artifacts** — there is no code in which such
problems could exist. Re-run this hunt once real plugin code and tooling are added.

---

## Entry template

Copy this block for each new finding. Keep entries dated and resolved ones in place.

```markdown
### YYYY-MM-DD — <short title>
- **Symptom:** <what you observe: error text, wrong behavior, failing command>
- **Root cause:** <why it happens, or "under investigation">
- **Remedy:** <the fix or current workaround; link the commit/PR when known>
- **Status:** Open | Monitoring | Resolved
```

Conventions:
- **Open** — confirmed, not yet fixed.
- **Monitoring** — mitigated or expected-but-watch; revisit if it recurs or conditions
  change.
- **Resolved** — fixed. Keep the entry, mark it `Resolved`, and note the fixing commit/PR.
