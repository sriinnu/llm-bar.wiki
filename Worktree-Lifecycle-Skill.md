# Worktree lifecycle skill

The Worktrees tab reads the **worktree-lifecycle** agent skill, installed for every coding agent at
`~/.agents/skills/worktree-task-retirement/`. Agents use the same scripts, so the menu bar and the
agents always agree.

## Scripts

| Script | Does | Writes |
|---|---|---|
| `wtr.py ls` | the listing (`--json`, `--stats`, `--sizes`, `--include-main`) | nothing |
| `wtr.py join / leave / note / build` | an agent says it is working here, adds a purpose, records a build | ledger events |
| `wtr_birth.py check / record / add` | the gate before creating a worktree: one shared pnpm store, a live-worktree cap, the owner recorded | ledger events |
| `wtr_audit.py` | delivery to remote main, uncommitted files, live processes → a verdict | nothing |
| `wtr_retire.py` | the only script that deletes: exact paths, audit-approved only, dry run unless `--execute` | removes the worktree, keeps the branch |
| `wtr_advise.py` | Jev suggestions, see [Jev advice](Jev-Advice) | ledger events |
| `ledger.py` | append-only event log with schema checks | `~/.agents/ledger/events.jsonl` |

## Audit verdicts

| Verdict | Meaning |
|---|---|
| CANDIDATE | every mechanical gate passes; a human still decides |
| KEEP | at least one gate failed, and the reason names it |
| STALE-REG | git registers it, the folder or `.git` link is gone |
| HUSK | an empty folder left by an agent |
| ORPHAN | files but no `.git`; inspect before removing |
| UNSCANNED | belongs to a repo that wasn't passed in |

## The git hook

A global `post-checkout` hook records every `git worktree add`, whichever agent or person runs it,
and warns when a repo is over its cap. It never blocks a checkout.
