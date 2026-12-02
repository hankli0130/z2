---
name: progress
description: Write a terse English progress report for the team from git history, given a commit range (or single commit) or a date range (or single day). Use when the user invokes /progress.
argument-hint: "<commit> | <start-commit> <end-commit> | <date> | <start-date> <end-date>"
disable-model-invocation: true
---

# Progress report

Turn git history into a short progress update the user pastes to their team. Readers are teammates who care what the product can now do, not how the code changed.

## 1. Resolve the input

Arguments: `$ARGUMENTS`

Decide the mode by what the arguments are:

- **Commits** (anything `git rev-parse --verify <arg>^{commit}` accepts: SHA, tag, branch, `HEAD~3`)
  - One commit → only that commit: `git log --no-merges -1 <c>`
  - Two commits (`a b` or `a..b`) → inclusive of both ends: `git log --no-merges <a>^..<b>`. If `<a>` is a root commit (no parent), use `git log --no-merges <b>` instead.
- **Dates** (`2025-11-30`, `11/30`, `11-30`; missing year means the current year)
  - One day → that whole day: `--since="<d> 00:00" --until="<d> 23:59:59"`
  - Two days → from start of the first through end of the second.
  - Run on the current branch: `git log --no-merges --since=... --until=...`

If the arguments are empty or fit neither mode, ask the user which range they want instead of guessing.

## 2. Collect the changes

For the resolved range, get each commit's message and the files it touched:

```bash
git log --no-merges --format='%h %ad %s%n%b' --date=short --stat <range>
```

Read the actual diff (`git show <sha>`) whenever a commit message is vague ("fix", "wip", "update"), so each bullet states what really changed.

Leave out:
- Merge commits (already excluded by `--no-merges`).
- Commits that only touch documentation: `*.md`, `docs/`, README, CHANGELOG, comments-only changes. A commit that mixes code and docs still counts, but describe only the code change.

If nothing is left, say so in one line and stop.

## 3. Write the bullets

Group by feature, not by commit. Several commits that build one thing become one bullet; one commit that does two unrelated things becomes two bullets. A fix to something added in the same range is part of that feature, not a separate "Fixed" bullet.

Each bullet:
- One sentence, ending with a period.
- Starts with a past-tense verb: Added, Fixed, Removed, Renamed, Restricted, Reworded, Moved, Replaced, Sped up, Split, Merged…
- Names things the way a user or teammate sees them (pages, menus, fields, reports, integrations), not file names, function names, or code identifiers.
- Packs the important specifics into the sentence (which fields, which countries, which page) instead of vague words like "various improvements".
- No ticket numbers, no SHAs, no author names.

Order: new features first, then changes to existing behavior, then fixes and rewording.

## 4. Output

Title line is the date span of the commits covered, as `M/D` without leading zeros:
- Single day → `11/30 progress`
- Multiple days → `11/28-11/30 progress`

For commit mode, take the dates from the commits in the range. For date mode, use the requested dates.

Print the report inside a plain fenced code block so it copies cleanly, with nothing else before or after it:

```
11/30 progress

- Added country to warehouses and sales platforms.
- Added production days, transit days and payment terms to manufacturers.
- Added purchase orders with lines, payment terms and status, under a new Purchasing menu.
- Added receiving stock against purchase order lines, in parts, with the source PO shown on each batch.
- Restricted restock shipping and low-stock counts to central warehouses in the platform's country.
- Reworded API error messages as single sentences without semicolons.
```
