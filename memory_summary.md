## User Profile

No durable user profile evidence has been consolidated yet. The current memory workspace contains no raw task memories and no rollout summaries, so future agents should rely on the live conversation until this folder has real evidence.

## User preferences

- No durable cross-task user preferences have been consolidated yet; avoid assuming preferences beyond the current run.

## General Tips

- Start with `phase2_workspace_diff.md` to determine whether this is an INIT run or an incremental update.
- Treat the current workspace as an empty baseline until real entries appear in `raw_memories.md` or `rollout_summaries/`.
- Do not invent task groups, user preferences, or reusable procedures without evidence from raw memories or rollout summaries.

## What's in Memory

### Older Memory Topics

#### cwd=C:\Users\Administrator\.codex\memories

- Empty Phase 2 baseline: raw_memories.md, phase2_workspace_diff.md, rollout_summaries
  - desc: Minimal initialization state only. Use this topic when checking why `MEMORY.md` does not yet contain task-group blocks; applicability is limited to `cwd=C:\Users\Administrator\.codex\memories` until real memory inputs are added.
