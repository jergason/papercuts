---
name: papercuts-fix
description: Sweep this repo's PAPERCUTS.md and fix small logged frictions that are safe to fix. Use when the user asks to fix papercuts, clean up papercuts, address logged papercuts, or "sand down" the repo.
disable-model-invocation: true
---

# Fix papercuts

`PAPERCUTS.md` collects reports of small frictions in this repository. Keep an entry only while a fix is still needed in version-controlled code, tests, scripts, configuration, or documentation.

## Steps

1. Read `PAPERCUTS.md` at the repo root. If it's missing or contains no entries, say so and stop.
2. Check each entry against the current working tree, including uncommitted changes. Classify it before changing code:
   - **Already fixed:** The relevant file or command shows that the reported problem has been resolved. A workaround that the next person would still need leaves the entry open.
   - **Repo-owned:** The problem remains and a plausible fix changes a version-controlled file in this repository.
   - **Out of scope:** The friction is a generic shell mistake, agent or tool limitation, sandbox restriction, external service behavior, or belongs to another repository.
   - Treat an external problem as repo-owned only when this repository should detect, document, or accommodate it.
3. Remove entries confirmed as already fixed and entries that are clearly out of scope from `PAPERCUTS.md`. Give the reason for each removal in the final summary and name the owning repository when apparent.
4. For each repo-owned entry, decide if it is **safely fixable in isolation**: a typo or stale command in docs, a missing or wrong script, a broken link, a small config fix, or an obviously wrong path. Make the fix.
5. Leave repo-owned entries that are ambiguous, require a design decision, or touch behavior beyond a small local correction.
6. Remove fixed entries from `PAPERCUTS.md`. Leave the file header and unresolved repo-owned entries intact. Log new friction you encountered during the sweep only if it still needs a repo change when you finish.
7. Report what you fixed during this sweep, what was already fixed, what was out of scope, and what repo-owned work remains.
