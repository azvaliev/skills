---
name: pr-explainer
description: Explain a pull request, diff or stack with a visual before and after. Delegate the page and all edits to a Claude Opus 5.6 subagent at high effort. The orchestrator never edits HTML.
---

# Explain a pull request

Use the sibling [artifact skill](../artifact/SKILL.md). Start with its [page guide](../artifact/references/page.md) and check `~/.config/review-pages/taste.md` for this request. Follow the [PR explainer](../artifact/references/pr-explainer.md) to compare the revisions and prepare one brief.

Use one builder and one page for the whole request. Return the reviewed local HTML unless the user asks for a Claude Artifact.
