# 🔄 Coding Workflow Skill

An [OpenClaw](https://openclaw.ai) skill that automates a three-phase coding workflow:

1. **Build** — Claude Code writes the code
2. **Review** — OpenAI Codex reviews it
3. **Address** — Claude Code fixes review findings

Everything flows through **GitHub PRs** with Codex findings documented in PR comments and commit messages — creating a complete audit trail.

## Why?

Two AI models catch more bugs than one. Claude Code is great at building; Codex is great at reviewing. This skill chains them together with GitHub's PR system so nothing falls through the cracks.

## Prerequisites

| Tool | Install |
|------|---------|
| [Claude Code](https://docs.anthropic.com/en/docs/claude-code) | `npm install -g @anthropic-ai/claude-code` |
| [OpenAI Codex](https://github.com/openai/codex) | `npm install -g @openai/codex` |
| [GitHub CLI](https://cli.github.com/) | `brew install gh` / `apt install gh` |

All three must be authenticated and in your PATH.

## Installation

### As an OpenClaw skill

Copy this directory into your OpenClaw workspace skills folder:

```bash
cp -r coding-workflow ~/clawd/skills/
```

OpenClaw will automatically detect it from the `SKILL.md` metadata.

### Standalone

Just use the automation script directly:

```bash
./scripts/build-review.sh /path/to/project feature/my-feature "Add rate limiting to the API"
```

## How It Works

```
Feature Branch → Claude Code Build → Commit & Push
    → gh pr create
    → codex review → Post findings as PR comment
    → Claude Code fixes → Commit with detailed recommendations
    → gh pr merge --squash
```

### The Commit Trail

Fix commits include exactly what Codex found and how it was handled:

```
Address Codex review findings

Codex recommended:
- Variable shadowing in do block: renamed body → mdBody
- Missing null check on response: added guard
- Hardcoded timeout: skipped — acceptable for CLI tool
```

### Clean Reviews

If Codex finds no issues, the workflow skips the fix phase and merges directly. A "clean review" comment is still posted to the PR for the record.

## Recommended Codex Config

```toml
# ~/.codex/config.toml
model = "gpt-5.3-codex"
model_reasoning_effort = "high"   # "xhigh" can cause thinking loops
```

## Usage

### Via OpenClaw

The skill activates automatically for coding tasks. Your agent will follow the workflow defined in `SKILL.md`.

### Via Script

```bash
# Basic usage
./scripts/build-review.sh ./my-project feature/add-auth "Add JWT authentication"

# The script handles everything:
# ✓ Creates branch
# ✓ Runs Claude Code
# ✓ Commits, pushes, creates PR
# ✓ Runs Codex review
# ✓ Posts review to PR
# ✓ Fixes issues if found
# ✓ Commits fixes with detailed message
# ✓ Prints summary
```

## License

MIT
