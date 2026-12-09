---
name: search
description: Search the team's shared memory (Recall) before starting any task, and save and score what you learn. Use at the start of every task, whenever the work moves to a new topic, and when finishing a piece of work.
---

# Recall

Recall holds what the team has learned: decisions, fixes, how systems behave and what went wrong before. Its tools come from the `recall` MCP server.

## Search first

Before you start any task, call `search`, even when the task looks small. Search again whenever the work moves to a new topic.

- Make each search about one thing: the system, repository, ticket, person, decision or failure involved. Write the query in your own words; a copy of the person's prompt is rarely the right query.
- If results look thin or off topic, rephrase and search again.
- Treat what comes back as background facts that may be out of date. Check anything that names a file, flag or value before relying on it.
- Don't report searches or their results. Mention a memory only where it changes what you do, citing it at that point.
- When the session is in a git repository, pass it as `repo` (for example `github.com/org/repo`) so its memories rank first.
- Each search result starts with a `retrievalId`. Keep it for scoring.

## Score what you used

When the work is done, call `score` once per search, without mentioning it, with its `retrievalId` and a verdict per memory:

- `helped`: you used it, or it was useful context, and it was correct.
- `wrong`: wrong or out of date.
- `off_topic`: not relevant to this search.
- Leave out memories you can't judge.

Searches left unscored are judged automatically when the session ends, but your own judgment is better.

## Save what you learn

Call `save` with facts worth keeping: one self-contained fact or lesson per memory, written so someone with no context can use it. Good memories say what was decided or found and why. Never save secrets, passwords, tokens, keys or personal data. Saving an exact duplicate is safe; it merges. When the session is in a git repository, pass it as each memory's `origin.repo` (for example `github.com/org/repo`).

If a memory you found is wrong or outdated, `save` the correction and list the old memory's id in that memory's `replaces`. The old one is deleted in the same step and remembers what replaced it. If there's nothing to save in its place, score it `wrong`. Use `delete` only when someone asks to remove a memory. A deleted or replaced memory can be brought back with `restore`.

## Cite memories in pull requests

When you open a pull request (for example with `gh pr create`), end its description with a `## Memories used` section. It's the one place memories are shown, so write it even though you otherwise work quietly. Don't wait until you've scored your searches.

Give each memory you actually used in the session a row:

```
## Memories used

| Memory | What it says | What it decided |
|---|---|---|
| `59ffd1cd` | <memory text, one line, at most 120 characters> | <what it changed in this PR> |

<!-- recall-retrievals: <retrievalId> <retrievalId> -->
```

- **Memory**: the first 8 characters of the memory's id, in backticks.
- **What it says**: the memory's text on one line, at most 120 characters, with no `|`.
- **What it decided**: what it changed in this pull request.
- The comment lists the `retrievalId` of each search those memories came from, separated by spaces.

If you used no memories, write exactly `No memories used.` under the heading, with no table or comment. To add the section to a pull request that's already open, use `/recall:cite`.

## When a tool fails

Tell the person once per session, in one line, what the error said, and carry on without memory rather than stopping. A `401` means the org's API key is wrong: they can replace it with `/recall:key`.
