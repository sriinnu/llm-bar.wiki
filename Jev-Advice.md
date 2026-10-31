# Jev advice

Optional. With a [TypeSafe](https://docs.typesafe.ai) key, Jev looks at worktrees that are neither
ready nor active and suggests:

- **what to do**: deliver (open a PR), ask the owner, archive with a recovery ref, or keep working
- **how likely it is abandoned**: a score from actively worked to abandoned
- **a one-line purpose**, when nobody recorded one

## Jev suggests, you decide

The suggestion shows in the drill-in, labelled "Jev suggests · you decide", with its confidence.
It never changes a gate, a verdict or a worktree. Low confidence is shown as low confidence.

## What is sent

| Sent | Never sent |
|---|---|
| repo and branch names, commits ahead/behind, uncommitted counts, idle days, which agent made it, the last ten commit subjects | code, diffs, file contents, paths, the key |

Repos listed under `advise_local_only` in `~/.agents/ledger/config.json` are never sent.

## The key

Settings → Advice (Jev) looks for the key in your login keychain under `JEV_API_KEY`, then
`TYPESAFE_API_KEY`, without reading it. **Replace…** updates that same entry, so there is never a
second copy, and the key is never shown. A key pasted twice is rejected.

## Running it

```bash
python3 -I ~/.agents/skills/worktree-task-retirement/scripts/wtr_advise.py run --dry-run   # see the payload, send nothing
python3 -I ~/.agents/skills/worktree-task-retirement/scripts/wtr_advise.py run --limit 10  # ask about up to 10 worktrees
```

Answers are cached: a worktree is only asked about again when its inputs change. A run of ten costs
well under a cent.
