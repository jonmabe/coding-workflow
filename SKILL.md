---
name: coding-workflow
description: Code with Claude Code, review with Codex, then address review with Claude Code. Use for all coding tasks — writing, refactoring, building features, fixing bugs.
metadata:
  {
    "openclaw": { "emoji": "🔄", "requires": { "allBins": ["claude", "codex", "gh"] } },
  }
---

# Coding Workflow: Build → Review → Address (via PR)

A three-phase workflow that uses **Claude Code** to build, **OpenAI Codex** to review, and **GitHub PRs** to document everything. Every review finding is tracked in commit messages and PR comments — nothing gets lost.

## Prerequisites

- [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code) (`claude`)
- [OpenAI Codex CLI](https://github.com/openai/codex) (`codex`)
- [GitHub CLI](https://cli.github.com/) (`gh`) — authenticated
- A git repo with a GitHub remote

### Recommended Codex Config

In `~/.codex/config.toml`:

```toml
model = "gpt-5.3-codex"        # or your preferred model
model_reasoning_effort = "high"  # "xhigh" can cause thinking loops
```

## The Workflow

### Phase 1: Build (Claude Code)

Create a feature branch and let Claude Code implement the task:

```bash
cd <project-dir> && git checkout -b <feature-branch>
claude -p --dangerously-skip-permissions "<task description>"
```

- Use `--dangerously-skip-permissions` for non-interactive execution
- For OpenClaw agents: use PTY mode (`pty: true`) and run in background for longer tasks

After Claude Code finishes, commit and push:

```bash
git add -A && git commit -m "<descriptive message>" && git push -u origin <feature-branch>
```

Then open a PR:

```bash
gh pr create --title "<PR title>" --body "<description>" --base main
```

### Phase 2: Review (Codex)

Run Codex review against the base branch:

```bash
codex review --base main
```

**Note:** The base branch is auto-detected by the included script. For manual runs, check your repo's default branch (`main` vs `master`).

For reviewing uncommitted changes instead:

```bash
codex review --uncommitted
```

**Capture the full review output** — it goes into both the PR comment and the fix commit message.

Post review findings as a PR comment:

```bash
gh pr comment <branch> --body "## Codex Review

<review output>"
```

### Phase 3: Address Review (Claude Code)

If Codex found issues, feed them back to Claude Code:

```bash
claude -p --dangerously-skip-permissions "A code review found these issues. Address ALL of them:

<codex review output>

Fix every issue. If a suggestion doesn't make sense, explain why you're skipping it."
```

**Commit with Codex recommendations in the message:**

```
Address Codex review findings

Codex recommended:
- <finding 1>: <what was done>
- <finding 2>: <what was done>
- <finding 3>: <skipped — reason>
```

The commit message **MUST** detail what Codex found and how each item was addressed or why it was skipped. This creates an auditable trail.

### Phase 4: Merge

```bash
gh pr merge --squash --delete-branch
git checkout main && git pull
```

## Automation Script

The included `scripts/build-review.sh` automates the entire workflow:

```bash
./scripts/build-review.sh <project-dir> <branch-name> "task description"
```

It handles:
- Branch creation (or checkout if exists)
- Claude Code implementation
- Commit, push, PR creation
- Codex review with auto-detected base branch
- Review posted as PR comment
- Claude Code fix pass (if issues found)
- Fix commit with detailed Codex recommendations
- Colored output, temp file cleanup, error handling

## Key Principles

- **Always use feature branches** — never commit directly to the default branch
- **PR comments preserve the review trail** — every Codex finding is documented on the PR
- **Commit messages detail Codex recommendations** — every fix commit lists findings and responses
- **If Codex review is clean**, skip Phase 3 and merge directly
- **Auto-detect the default branch** — don't hardcode `main` or `master`

## Quick Reference

| Phase | Tool | Key Command |
|-------|------|-------------|
| Build | Claude Code | `claude -p --dangerously-skip-permissions "task"` |
| PR | gh | `gh pr create --title "..." --body "..." --base main` |
| Review | Codex | `codex review --base <default-branch>` |
| Comment | gh | `gh pr comment --body "## Codex Review ..."` |
| Address | Claude Code | `claude -p --dangerously-skip-permissions "Fix: ..."` |
| Commit | git | Commit message lists each Codex finding + response |
| Merge | gh | `gh pr merge --squash --delete-branch` |
