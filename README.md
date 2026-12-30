# Review Pages

Give your agent a diff, a screenshot or a set of results. Get one HTML page that shows what changed and why it matters.

- [`/artifact`](skills/artifact/SKILL.md) makes visual explanations, comparisons and setup guides.
- [`/pr-explainer`](skills/pr-explainer/SKILL.md) shows the same task before and after a pull request, including the step that changed the outcome.

> /pr-explainer Show the chart team why changing the line color worked in light mode but failed in dark mode. Use the same edit on both builds.

![The Visits line stays blue in dark mode before the fix and turns orange afterward.](skills/artifact/examples/case.png)

> /artifact Should we keep the thumbnail cache? Show what it saves and what customers see when an image changes.

[See the cache comparison](skills/artifact/examples/comparison.png). Both examples use fictional data.

## Install

Use an agent that can delegate to Claude Opus 5.6 at high effort and open a browser to check the result. The page opens locally. Publishing to Claude is optional and requires access to Claude Artifacts.

Copy both folders side by side into your agent’s skills directory. From this checkout, for a fresh Claude Code install, run

```sh
mkdir -p ~/.claude/skills
cp -R skills/artifact skills/pr-explainer ~/.claude/skills/
```

For agents using `~/.agents/skills`, use that directory instead. If either name already exists, back up your copy before installing. Start a fresh session.

## Make it yours

Both skills check `~/.config/review-pages/taste.md` each time. If you skip this, the defaults work as-is. To get started, edit a private copy of [the example](taste.example.md).

```sh
mkdir -p ~/.config/review-pages
cp -n taste.example.md ~/.config/review-pages/taste.md
```

You can also show your agent a page you like and one you’d change. Ask it to suggest three preferences. Save the ones you want. A specific request always takes priority over style defaults.
