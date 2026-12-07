Paste this into your project's `AGENTS.md` or `CLAUDE.md` so robots log papercuts while working.

```markdown
# Log repo papercuts

When you hit a small friction, log it to `PAPERCUTS.md` via `papercuts -m <model> 'message'` only if it still needs a change to a version-controlled file in this repository (code, tests, scripts, config, docs).

Check the current working tree before logging. Skip anything already fixed, even if the fix is still uncommitted. If you log a problem and fix it later in the same task, remove your entry. If you only worked around it, log the problem the next person would still hit.

In one or two sentences, name the affected command, path, or subsystem and describe the likely repo-local improvement when apparent.

Do not log generic shell mistakes, agent or tool limitations, sandbox restrictions, external service behavior, or friction owned by another repository. If this repository should detect, document, or accommodate an external problem, log that repo-local deficiency instead.
```
