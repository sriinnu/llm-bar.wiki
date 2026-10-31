# Agents and discovery

## Finding repos, with no setup

1. **Agent folders**: worktrees under each agent's known folder point back to their main repo.
2. **Neighbours**: repos next to those (your projects folder), if they have worktrees.
3. **The ledger**: any repo an agent recorded in `~/.agents/ledger/events.jsonl`.
4. **Extra folders**: optional, Settings → Worktrees.

Discovery reads the filesystem only (no git calls) and takes about 40 ms.

## Which agent made it

| Agent | Where its worktrees live | Status |
|---|---|---|
| Codex | `~/.codex/worktrees/<name>/<repo>` | seen on disk |
| Claude Code | `<repo>/.claude/worktrees/<name>` | seen on disk |
| ribhu | `~/.ribhu/worktrees/<repo>/fork-N` | from its source |
| Cursor | `~/.cursor/worktrees/<name>` | from the app's code |
| VS Code | `<parent>/<repo>.worktrees/<name>` | from the app's code |
| Qwen Code | `<repo>/.qwen/worktrees/<name>` | from its docs |
| opencode | `~/.local/share/opencode/worktree/<project>/<name>` | from its code |
| pi, cline, gemini, copilot, grok | no known convention | unknown |

Anything that matches no rule shows as **unknown**, never a guess. An agent that records its
worktree in the ledger is always named correctly, and that record wins over the folder rule.

VS Code and Cursor share the sibling-folder layout, so a hand-made Cursor worktree reads as VS Code.

## Who is working now

Agents rarely keep their own working directory inside a worktree: they work through child
processes (shells, git, node). LLM Bar walks each process inside a worktree up its parent chain to
the nearest agent, so one Claude Code session with five shells counts as one agent.
