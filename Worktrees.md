# Worktrees

Every git worktree any coding agent created, across all your repos.

## At a glance

The tab opens with four numbers (worktrees, agents working now, ready to retire, disk used) and a
14-day trend. Below them, **Needs you** lists at most three things worth acting on: worktrees ready
to retire, and repos over their worktree limit.

## Views

| View | Shows |
|---|---|
| **Lifecycle** | working · in progress · ready · idle 7d+ · stale, with each worktree's retirement checklist |
| **Agents** | which agent is working where; a 24-hour timeline once history has built up |
| **Branches** | a repo's worktrees as forks off `origin/main`; line length = commits ahead |
| **Disk** | size per repo: ready to retire, uncommitted, the rest |

Group any list **by project** (📁), **by agent** (👥) or not at all (≡) with the small control next
to the list title.

## Stages

| Stage | Rule |
|---|---|
| working | a live agent process, or an agent that joined it |
| ready | the audit says the code is on main, nothing uncommitted, no agent |
| idle 7d+ | no agent and no activity for a week |
| stale | git still registers it but the folder or its `.git` link is gone |
| in progress | everything else |

## Drill-in

Click a row for: branch, where it was created from, which agent created it, owner, agents now,
drift from `origin/main` and when it was last fetched, last build, size, Jev's suggestion (if any),
and the retirement gates:

- code is on main
- no uncommitted files
- no agent working
- owner recorded

## Actions

Open a terminal in the worktree, reveal it in Finder, copy its path or branch. For worktrees that
pass every gate, **Copy Retire Command** copies a dry run of the skill's guarded retire script.
LLM Bar itself never removes anything.

## Refresh and cost

The listing runs in the background every 10 minutes and when you open the popover if it is more
than a minute old. It never fetches and never takes git locks. Sizes and the audit run every sixth
refresh, or ⌥-click the refresh button. Sizes leave out `node_modules` and pnpm's virtual store:
those are hard links into one shared store.
