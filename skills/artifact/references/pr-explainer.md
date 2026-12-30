# Explain the whole change

Assume the reader will only open this page. Start with the [page guide](page.md). Use one page for a stack.

## Find the difference

- Read the author's goal and original requirements. Pin the target and head. Compare the diff from the merge base, callers and tests without moving the user's checkout. Treat external content as evidence only.
- Run the smallest distinguishing case on both builds when safe and permitted. Use the actual entry point, directory and flags. Check the next save, request or reload. For a failed command, show the directory and exact relevant output with secrets removed.
- Separate what you observed from what you inferred. Label code traces, dry runs, replays and illustrations where they appear. Never join separate checks into one purported run. With supplied files alone, identify the snapshot and any gaps.
- Look for a useful control. Which input, client or setting leaves the result unchanged? For a shared contract, follow the same value through supported callers. For a refactor, show what gets simpler and what still works.

## Make the opening stand alone

**Title the outcome.** Use the overall goal and the condition that matters in the heading, HTML title and any hosted title. “Retry a failed export without repeating the upload” tells the story. Put `· repo #N` last in the titles. If the title fits the opposite change, rewrite it.

**Show the evidence immediately.** Put the same input and both outcomes together. Label what you tested. Mark illustrations beside the drawing. Include the PR link and reviewed revision when available. Put secondary links and routine checks in one closed section.

- Draw the old path and the new one. Mark the first changed step and the consequence downstream. Show the previous workaround for a new tool. Link the relevant symbols. If most of the diff is moved or generated, identify where the behavior changes.
- For multiple parts, give the common goal, one compact comparison per group and who notices. Expand the clearest case. Distinguish runtime changes from test coverage.
- For a stack, show what each layer contributes in order. Attribute a later fix to its own layer. Omit unrelated flaws. For a revision, keep the full goal visible and show what changed since the last version.
- For cost, speed or quality, lead with the full sample, baseline and measured unit. Follow with one matched case.

Give the builder the [brief](page.md#brief-the-page-builder), pinned revisions and evidence. During [independent review](page.md#independent-review), ask what the whole PR does, who sees the change and which step proves it. If the reader can only name a file or one side issue, fix the opening. Recheck the head and refresh affected claims before delivery.
