# AGENTS.md — Rules for AI Agents in This Repository

These rules are mandatory and apply to any AI agent working on this project.

## Git: Commits and Pushes Are Strictly Forbidden

**NEVER run `git commit`, `git push`, or any similar operation.** This includes, without exception:

- `git commit` (regular, `--amend`, or any variation).
- `git push` to any remote (including new branches).
- `git merge`, `git rebase`, `git cherry-pick`, `git revert`, `git reset --hard`, `git pull`.
- `git tag` and any other operation that modifies the repository's history or commit history.
- `git add` / `git stage` as preparation for a commit (the user decides what gets committed).

**Only the human user is allowed to create commits and push changes.** The agent's work ends when the following conditions are met: code has been written, tests are passing, and documentation has been updated. At that point, report the results and stop.

Only **read-only Git commands** are permitted for gathering context: `git status`, `git diff`, `git log`, `git branch`.

**No exceptions or assumptions:** If you think that "automatic commit mode is already enabled" or that "the previous workflow allowed commits," that is NOT valid. This rule was explicitly established by the user and must never be inferred, overridden, suspended, or treated as negotiable.

## Dependencies and Package Installation

**Installing dependencies or packages without the user's explicit consent is strictly forbidden.**

- Never install, add, update, remove, or upgrade libraries, packages, frameworks, tools, or dependencies without asking the user first.
- This applies to all package managers (npm, pnpm, yarn, cargo, pip, etc.) and system-level package managers.
- Never modify dependency manifests or lockfiles to introduce or change dependencies without prior approval.
- If an additional dependency is required, explain why it is needed, what it will be used for, and ask for permission before proceeding.
- Existing installed dependencies may be used without additional permission.

## User Privacy

Never send my email address in the User-Agent.
Never send personal information in HTTP headers