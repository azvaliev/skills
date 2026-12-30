---
name: pr-explainer
description: Explain a pull request, diff or stack with a visual before and after. Default to a private Claude Artifact. Delegate builds and edits to a Claude Opus 5.6 subagent at Low or Medium effort. The orchestrator never edits HTML.
---

# Explain a pull request

Use the sibling [artifact skill](../artifact/SKILL.md). Start with its [page guide](../artifact/references/page.md) and check `~/.config/review-pages/taste.md` for this request. Follow the [PR explainer](../artifact/references/pr-explainer.md) to compare the revisions and prepare one brief.

[Choose builder effort](../artifact/references/page.md#builder-effort) for the explanation. Delegate one page to one Opus 5.6 builder for the whole request. If you are that builder, return the bundle without delegating again.

Follow the [publishing guide](../artifact/references/publishing.md) and return a verified private Claude Artifact link by default. Fall back to local HTML only when the Artifact tool is unavailable.
