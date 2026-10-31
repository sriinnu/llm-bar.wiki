# Tabs

Switch with the segmented control or **⌘1 / ⌘2 / ⌘3**. **⌘R** refreshes, **⌘,** opens Settings,
**⌘Q** quits.

## Lanes

Every Claude Code provider launcher in `~/.claude_config.zsh`, parsed from its `lcp-help` block.

| Dot | Meaning |
|---|---|
| green | ok |
| yellow | rate limited |
| red | auth, balance, down or error |
| orange | no key |
| grey | not probed yet |

Each lane shows its description, the last probe's latency and, with
[kosha](https://github.com/sriinnu/kosha-discovery), the model's price. The terminal button opens
the lane in a new Ghostty window (or Terminal). A red dot on the menu bar icon means a lane needs
attention.

## Models

| Source | Row actions |
|---|---|
| llama.cpp | start / stop `llama-server`, open in Claude Code (`lcp <model>`) |
| Ollama | open in Claude Code (`ollama launch claude --model <name>`), chat (`ollama run`) |
| Hugging Face | reveal in Finder |

Right-click any model for **Copy Path**, **Copy Name** and **Reveal in Finder**. Names that don't
fit show in full in a tooltip.

## Worktrees

See [Worktrees](Worktrees).
