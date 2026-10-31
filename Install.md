# Install

## Homebrew

```bash
brew install --cask sriinnu/tap/llmbar
```

## Release zip

Download `LLMBar-<version>.zip` from [Releases](https://github.com/sriinnu/llm-bar/releases), unzip,
and move **LLM Bar** to Applications. Every release is signed with a Developer ID and notarized by
Apple, so it opens without warnings.

Updates arrive through Sparkle: the ⟳ button in the popover's status bar checks now.

## From source

```bash
git clone https://github.com/sriinnu/llm-bar.git
cd llm-bar
./bundle.sh               # build, ad-hoc sign, install to /Applications, launch
./bundle.sh --no-install  # build LLMBar.app in place only
```

Requires macOS 14 and the Xcode Command Line Tools (`xcode-select --install`).

## First launch

LLM Bar lives only in the menu bar (no Dock icon). If you don't see it, your menu bar may be full
or hidden behind a menu bar manager; expand that and drag LLM Bar into the visible group.

Turn on **Launch at login** in Settings → General.

The Worktrees tab needs the [worktree lifecycle skill](Worktree-Lifecycle-Skill). Without it the
tab tells you where it looked.
