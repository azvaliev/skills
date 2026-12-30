# Skills

## Install

Install all skills with [`npx skills`](https://github.com/vercel-labs/skills). For Claude Code, run

```sh
npx skills add azvaliev/skills -g -a claude-code -s '*'
```

## Artifacts

Get a private Claude Artifact that puts the answer first.

### Why use it

Three before-and-after examples with fictional data.

- [Weigh $60 in savings against 8 stale thumbnails](skills/artifact/examples/comparison.png)
- [Spot the chart bug that only appeared in dark mode](examples/dark-mode.png)
- [See where to click to schedule a weekly report](examples/setup.png)

### Skills

- [`/artifact`](skills/artifact/SKILL.md) turns a question, screenshot or set of results into a visual explanation.
- [`/pr-explainer`](skills/pr-explainer/SKILL.md) uses `/artifact` to show the same task before and after a pull request.

Your agent delegates the page to Claude Opus 5.6 at [Low or Medium effort](skills/artifact/references/page.md#builder-effort) and checks it in a browser. Without [Artifact publishing access](https://code.claude.com/docs/en/artifacts#availability), it returns local HTML.

Set your own defaults in `~/.config/review-pages/taste.md` ([example](taste.example.md)).
