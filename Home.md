# LLM Bar

Every model you can reach, and every worktree your agents made, in the macOS menu bar.

LLM Bar is a native menu bar app for people who run coding agents all day: your local models
(llama.cpp, Ollama, Hugging Face), your Claude Code provider lanes with live health, and every git
worktree your agents created, with who is working where and what is safe to clean up.

## Start here

- **[Install](Install)**: Homebrew, the release zip, or build from source
- **[Tabs](Tabs)**: Lanes, Models and Worktrees, and what each row can do
- **[Worktrees](Worktrees)**: the four views, the drill-in, grouping, and the retirement gates
- **[Agents and discovery](Agents-and-Discovery)**: how LLM Bar finds worktrees and which agent made each one
- **[Worktree lifecycle skill](Worktree-Lifecycle-Skill)**: the agent skill behind the Worktrees tab
- **[Jev advice](Jev-Advice)**: optional suggestions from TypeSafe; you decide
- **[Themes](Themes)** and **[Settings](Settings)**
- **[Privacy](Privacy)**
- **[Releasing](Releasing)**: signed commits, signed tags, notarized releases

## Principles

1. **Read-only.** LLM Bar never deletes, resets or commits anything in your repos.
2. **One source of truth.** The app reads the same listing your agents use, so they never disagree.
3. **Suggestions, not decisions.** Anything a model says is shown next to your controls, never wired to one.
4. **Native.** AppKit + SwiftUI, macOS text styles, template menu bar icon, System Settings-style settings.
