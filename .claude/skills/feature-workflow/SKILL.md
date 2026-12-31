---
name: feature-workflow
description: >
  The mandatory recon → issue → branch → commit → PR workflow for every change in this repository.
  Use when starting any feature/fix, before writing new code of any kind, when checking whether
  something already exists in the codebase or in a shared library, creating a GitHub issue, creating
  a branch, committing, opening a pull request, or verifying a change before submission.
  Covers the mandatory pre-implementation recon checklist, branch naming,
  conventional commit format, the PR body template, stacked PRs, the build-only verification rule,
  and the local git/gh pager environment gotchas.
---

# Feature Workflow (Issue → Branch → PR)

Every change goes through a GitHub issue and a PR. **Never commit directly to the main branch.**

## Exception: genuinely small changes
An issue and a PR for a one-file CSS tweak or a docs refresh is more overhead than the change
itself, so the user waives the workflow for those and commits them straight to the main branch.
Applies when the change is small, self-contained and needs no review to be understood.

Never *assume* the waiver: do the work, then ask "master direkt oder Branch + PR?" and let the
user pick. If they say master, commit and offer the push — don't re-argue the workflow. Anything
touching the data model, migrations, permissions or more than a couple of files goes the normal route.

## Everything on GitHub is written in English
Issue titles and bodies, PR titles and bodies, **PR comments and review replies**, commit
messages — all English, even when the conversation with the user runs in another language.
The only exception is an established term with no real equivalent in English — translating those
would obscure what the record is.

## Environment gotchas (this machine)
- Git and GitHub go through `Scripts/repo.py`; it handles the pager, the German git output and `--json`.
  `python3 Scripts/repo.py --help` before reaching for a raw `git`/`gh` line — a missing action is
  added to the script, not typed by hand.
- Interactive git flags (`-i`) don't work. `gh` is authenticated — no need to ask.

## 0. Recon — before writing a single line

The most common failure is rebuilding something that already exists three folders over. Recon is
not optional and it is **not** waived for small changes — small changes are exactly where it gets
skipped.

Answer all four, and **report the answers to the user before implementing** (two or three lines, not
a document). That is the cheapest possible moment for them to say "das gibt's schon in X".

1. **Does it already exist?** Search the *source*, in three places:
   - this repository — `python3 Scripts/find.py "concept" --text` for the concept and its synonyms,
     not just the exact name you'd pick
   - the shared libraries this repository references, in their own checkout
   - the reusable-component and helper projects or crates of this repository
   A generated inventory is a starting point, never the verdict — regenerate it, then still confirm
   in the source.
2. **What is the nearest existing pattern?** Name the closest existing feature and follow its shape.
   Copying a sibling beats inventing a structure, and it keeps the codebase readable.
3. **Which integration points does this touch?** Walk the list explicitly, don't guess. The project's
   own `.claude/CLAUDE.md` and the appendix at the end of this skill name them.
4. **What is the smallest version that solves it?** If a rung above "write new code" holds, take it
   and say so.

For a wide sweep — "do we handle X anywhere?", spanning many folders and naming conventions — use
the `Explore` agent rather than pulling twenty files into context. Phrase the task as *"does X
already exist, and what is the nearest existing pattern"*, not just *"find X"*.

## 1. Issue first
- `python3 Scripts/repo.py issue-create --title "..." --label "..." --file body.md` — descriptive
  title, markdown body with `- [ ]` task lists, related issues linked. Missing labels first, with
  `repo.py label`.
- **It is assigned automatically**, and so is every pull request. An unassigned item on a
  one-maintainer repository reads as nobody's, which is never what it means. Anything that arrived
  another way: `python3 Scripts/repo.py assign`.
- Big topics: group related issues, close them from **one** PR (`Closes #A, closes #B`).
- **Drafts and screenshots go in as pictures**: `--attach a.png 'b.png#What b shows'` on `issue-create`, `issue-edit`,
  `comment`, `close`, `pr-create` and `pr-edit`. Never commit them for that, and never name a tool only this machine
  reaches (Penpot): nobody else can open it.

### Findings of a review (the `ux` skill's Blocker / Major / Minor)
A review is filed before anything is fixed, so the findings outlive the conversation.

- **The usual case: one issue per severity**, at most three: `UX review <area>: blockers`, `... major`,
  `... minor`. Each finding is a `- [ ]` line in that issue: heuristic, place, what happens to the user,
  the fix, and whether it was seen running or read in the code. A severity without findings gets no
  issue. The three are worked in that order, one branch and PR each, `Closes #N`.
- **Only with very many findings that do not depend on each other**: an epic per severity, one
  sub-issue per finding (or per group that has to change together), opened with `issue-create --parent EPIC`
  (`--blocked-by N` when one has to wait for another). GitHub then keeps the list and its progress; on Forgejo,
  which has neither, a `- [ ] #N` task list in the epic. Findings that share a screen or a redesign stay in one
  issue: splitting them makes PRs that overwrite each other.
- When unsure, take the three issues; the user has found them enough so far.
- The findings are reported to the user first (counts per severity, one line each), the issues filed
  after, and the work starts with the most severe one.

## 2. Branch
- Off the main branch: `python3 Scripts/repo.py branch feat/NNN-short-slug` (or
  `fix/NNN-short-slug`) — `NNN` = issue number, slug = kebab-case. It pulls first and refuses a
  dirty tree.
- Several branches to click through in one round: `repo.py test-branch test/topic feat/a fix/b`.
  **A test branch is never pushed** — everything in it is already on the branches it merged, so a copy
  on GitHub is a branch nobody reviews and nothing merges.

## 3. Implement + commit
- Conventional Commits, English: `feat(scope): summary (#NNN)` / `fix(scope): summary`.
- One logical change per commit; `docs(skills): ...` for skill updates is normal.
- **.NET: never commit EF migrations** — the folder is git-ignored on purpose.

## 4. Verify — use the scripts, not ad-hoc command chains

The project's language script is the first choice for building, testing and checking - whatever
`Scripts/` holds for it:

| Project | Verify | Dependencies |
| --- | --- | --- |
| .NET (also Godot with C#) | `python3 Scripts/dotnet.py verify` | `python3 Scripts/dotnet.py packages --vulnerable` |
| Rust | `python3 Scripts/rust.py verify` | `python3 Scripts/rust.py packages` |
| C++ / Qt / KDE | `python3 Scripts/cpp.py verify` | - |
| Java (javac or Maven) | `python3 Scripts/java.py verify` | `python3 Scripts/java.py packages --outdated` |
| PHP | `python3 Scripts/php.py verify` | - |
| JavaScript / TypeScript | `python3 Scripts/web.py verify` | - |

`verify` is the build without incremental shortcuts, the tests, the linters and formatters the
language has, and the licence lines - each script says what it covers in `--help`. Do not rebuild
any of that out of `<tool> … | grep …`: the tools on this machine speak **German**, so hand-written
greps for `error`/`warning` silently miss things, and every unique command line costs a permission
prompt. Counting warning lines that way once hid a high-severity package advisory (`NU1903`, no file
position, never matched `warning CS`) and counted each warning once per referencing project.

- The build must be clean. `verify` reports warnings on **changed lines**, which is the signal;
  pre-existing ones in the same file are listed separately and are not yours to fix.
- New, changed or now-unused user-facing strings go through the project's translation script, never
  by hand: `Scripts/translations.py add|update|remove {Area}` for .NET resources (the `localization`
  skill), `Scripts/i18n.py update` for gettext (the `i18n` skill).
- **Never install browsers/Playwright** — the user tests the UI manually.
- Non-trivial pure logic: leave a runnable check behind, mention the cases in the PR body.

### Noticing a third repetition
When you catch yourself running the same shape of command a third time, **ask whether to add it to
`Scripts/`** rather than building it silently. The user wants that small gate — it is their chance to
say the tool is aimed wrong before it becomes the documented path. Asking costs one sentence; a
wrong-shaped script costs every future use.

A script that belongs to every project goes in the shared devscripts checkout rather than in one
repository's `Scripts/`; a script about this project's domain stays here. Rules either way: absolute
paths derived from its own location, values that cannot drift (force the tool's language to English,
read the project list from the project file), refuse rather than half-apply, non-zero exit on failure.

## 5. Pull request
`python3 Scripts/repo.py pr-create --title "feat(scope): summary" --file body.md` — body template:

```markdown
Closes #NNN

## What
- Bullet list: what was touched (data model, logic, UI, translations, packaging), key decisions inline

## Skipped (per issue)        <- only if something was deliberately left out
...

## Verified
- `Scripts/<language>.py verify` clean
- <logic checks run; for a .NET data change: migration applied to the dev database, not committed>
```

- **Stacked PRs**: if the branch depends on an unmerged PR, base it on that branch and note
  "**Stacked on #X** — merge that first, then re-target to the main branch" at the top of the body.
