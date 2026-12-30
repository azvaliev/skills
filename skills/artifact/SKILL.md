---
name: artifact
description: Make or update a visual HTML page, comparison, eval report or setup guide. Default to a private Claude Artifact. Delegate builds and edits to a Claude Opus 5.6 subagent at Low or Medium effort. The orchestrator never edits HTML.
---

# Make a visual explanation

Start with the [page guide](references/page.md), including the optional `~/.config/review-pages/taste.md` check on every request. For a pull request, also use the [PR explainer](references/pr-explainer.md).

Whether invoked directly or picked up mid-task, gather the evidence, [choose builder effort](references/page.md#builder-effort) and delegate the page to a Claude Opus 5.6 subagent. Review the rendered result and send corrections to the builder. Only the assigned builder writes or edits the page. If you are that builder, return the bundle without delegating again. If the builder is unavailable, say so and stop.

By default, [publish the reviewed bundle](references/publishing.md) as a private Claude Artifact and return the verified link. Fall back to local HTML only when the Artifact tool is unavailable.
