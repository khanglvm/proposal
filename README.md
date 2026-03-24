# Proposal — Deterministic Feature Implementation Skill

A Claude Code skill that enforces a complete implementation workflow with state-tracked checkpoints. Every step writes a checkpoint, every transition verifies the previous one, and a completion audit catches skipped steps.

## Install

```bash
# Copy into your Claude Code skills directory
git clone https://github.com/khanglvm/proposal.git ~/.claude/skills/proposal
```

## Usage

```
/proposal "Add user authentication to the app"
/proposal plans/auth/phase-02-api.md --auto
/proposal "implement dashboard" --fast
```

## Modes

| Mode | Flag | Behavior |
|------|------|----------|
| interactive | (default) | Full workflow with review gates |
| auto | `--auto` | Auto-approve, no stops |
| fast | `--fast` | Skip research |
| parallel | `--parallel` | Multi-agent execution |
| no-test | `--no-test` | Skip testing step |

## How It Works

1. **State file** (`.proposal-state.md`) tracks every step as a checkbox
2. Each step verifies the previous checkpoint before starting
3. Mandatory agent spawns for testing, review, and finalization
4. Completion audit validates all checkpoints before marking done
5. Skipped steps = audit failure = workflow incomplete

## Workflow

```
Intent → Research → Plan → Implement → Test → Review → Finalize → Audit
```

Review gates pause for user approval in all modes except `--auto`.

## Key Enforcement

- Steps 4-6 (test, review, finalize) MUST delegate to subagents
- State file audit catches any skipped mandatory steps
- No stopping mid-workflow except at review gates
