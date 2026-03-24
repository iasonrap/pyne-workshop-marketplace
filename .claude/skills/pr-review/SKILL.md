---
name: pr-review
description: Reviews a pull request and enforces the no-capital-letters convention for this project. Use when the user asks to review a PR.
user-invocable: true
allowed-tools: "Bash, Read, Grep, Glob"
---

Review the pull request specified in $ARGUMENTS (PR number or URL). If no argument is given, review the current branch's open PR.

## Steps

1. **Fetch the diff** using `gh pr diff $ARGUMENTS`
2. **Check for capital letters** in all added lines (lines starting with `+`)

## Capital Letters Rule

This project does not allow uppercase letters in code. For every violation:
- Report the file name and line number
- Show the offending line
- Suggest the lowercase version

Use this command to find violations:
```
gh pr diff $ARGUMENTS | grep '^+' | grep -n '[A-Z]'
```

## Output Format

**Capital Letter Violations** — list each violation with file, line, and fix suggestion. If none found, say "No capital letters found."

**Verdict** — `Approve` if no violations, otherwise `Request Changes`.
