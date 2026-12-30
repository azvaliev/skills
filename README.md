# Skills

## Review Pages

Give your agent a diff, a screenshot or a set of results. Get one HTML page that shows what changed and why it matters.

- [`/artifact`](skills/artifact/SKILL.md) makes visual explanations, comparisons and setup guides.
- [`/pr-explainer`](skills/pr-explainer/SKILL.md) uses `/artifact` to show the same task before and after a pull request, including the step that changed the outcome.

### Install

Install both together in Claude Code, then start a fresh session.

```sh
npx skills add azvaliev/skills -g -a claude-code -s artifact pr-explainer
```

Your agent needs to delegate to Claude Opus 5.6 at high effort and open a browser to check the result. You get local HTML by default. Ask for a Claude Artifact if you want one.

### Make it yours

Both skills work out of the box. For your own defaults, copy [the example](taste.example.md) to `~/.config/review-pages/taste.md` and edit it. Each run reads this private file for audience, tone and layout. Your prompt takes priority.

### Examples

> /pr-explainer Show the chart team why changing the Visits line to orange worked in light mode but failed in dark mode. Use the same edit on both builds.

![The Visits line stays blue in dark mode before the fix and turns orange afterward.](skills/artifact/examples/case.png)

See the [thumbnail cache comparison](skills/artifact/examples/comparison.png) for a performance report. Both examples use fictional data.
