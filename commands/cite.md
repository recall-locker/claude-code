---
description: Add the "Memories used" section to a pull request's description.
argument-hint: "[pull request number or URL]"
---

Add a `## Memories used` section to the description of pull request $ARGUMENTS, or of the current branch's open pull request if none is given.

1. Read the description with `gh pr view <pr> --json body`.
2. Write the section from the memories you actually used in this session. Don't wait for scores.
3. Replace any `## Memories used` section already there, or add it at the end. Leave the rest of the description as it is.
4. Save it with `gh pr edit <pr> --body-file <file>`.

Use exactly this format:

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

If you used no memories, write exactly `No memories used.` under the heading, with no table or comment.
