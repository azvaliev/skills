---
name: artifact
description: Make or update a visual HTML page, comparison, eval report or setup guide. Default to a private Claude Artifact. Delegate page creation and edits to Claude Opus 5.6 at high effort. The orchestrator never edits HTML.
---

# Make a visual explanation

Start with the [page guide](references/page.md), including the optional `~/.config/review-pages/taste.md` check on every request. For a pull request, also use the [PR explainer](references/pr-explainer.md).

Gather the evidence, brief a fresh Claude Opus 5.6 subagent at high effort, then review the rendered page. Only the assigned builder creates or edits the page, including corrections. If you are that builder, return the bundle to the orchestrator without delegating again. If the builder is unavailable, say so and stop.

By default, [publish the reviewed bundle](references/publishing.md) as a private Claude Artifact and return the verified link. Fall back to local HTML only when the Artifact tool is unavailable.
