# Skills

## Install

Install all skills for your agent, then start a fresh session.

<details>
<summary>Claude Code</summary>

```sh
npx skills add azvaliev/skills -g -a claude-code -s '*'
```

</details>

<details>
<summary>Codex</summary>

```sh
npx skills add azvaliev/skills -g -a codex -s '*'
```

</details>

<details>
<summary>Cursor</summary>

```sh
npx skills add azvaliev/skills -g -a cursor -s '*'
```

</details>

<details>
<summary>Gemini CLI</summary>

```sh
npx skills add azvaliev/skills -g -a gemini-cli -s '*'
```

</details>

<details>
<summary>GitHub Copilot</summary>

```sh
npx skills add azvaliev/skills -g -a github-copilot -s '*'
```

</details>

<details>
<summary>OpenCode</summary>

```sh
npx skills add azvaliev/skills -g -a opencode -s '*'
```

</details>

## Review Pages

Give your agent a diff, a screenshot or a set of results. Get one HTML page that shows what changed and why it matters.

- [`/artifact`](skills/artifact/SKILL.md) makes visual explanations, comparisons and setup guides.
- [`/pr-explainer`](skills/pr-explainer/SKILL.md) uses `/artifact` to show the same task before and after a pull request, including the step that changed the outcome.

Both skills return a private Claude Artifact link by default. You get local HTML only if your agent lacks [Artifact publishing access](https://code.claude.com/docs/en/artifacts#availability).

Your agent needs to delegate to Claude Opus 5.6 at high effort and open a browser to check the result.

### Make it yours

Both skills work out of the box. For your own defaults, copy [the example](taste.example.md) to `~/.config/review-pages/taste.md` and edit it. Each run reads this private file for audience, tone and layout. Your prompt takes priority.

### Examples

> /pr-explainer Show the chart team why changing the Visits line to orange worked in light mode but failed in dark mode. Use the same edit on both builds.

![The Visits line stays blue in dark mode before the fix and turns orange afterward.](skills/artifact/examples/case.png)

See the [thumbnail cache comparison](skills/artifact/examples/comparison.png) for a performance report. Both examples use fictional data.
