# Sprint Summary Dashboard — a Claude Skill

A [Claude Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that builds a live, self-contained HTML **Sprint Summary Dashboard** — the artifact a PM or Scrum Master actually wants to glance at mid-sprint, not a document to read.

It follows the shape of a native Jira dashboard (Current Sprint Details, Sprint Health, Sprint Burndown, assignee breakdowns, Cycle Time vs. Lead Time) but adds what a stock Jira dashboard doesn't compute for you: an overall Green/Amber/Red health verdict, work-item aging, flow & predictability, and an **Executive AI Advice** panel that reads the sprint's actual numbers the way a principal PM would and tells the reader what's genuinely worth worrying about.

![Sprint Summary Dashboard preview](docs/dashboard-preview-hero.png)

*(Sample dashboard shown above uses fully fictional data — see [`examples/`](examples/).)*

## Why this exists

I originally published a **Sprint Report Generator** skill (a point-in-time Word doc for sprint close-out). Several people who tried it asked for the same thing but as a dashboard they could glance at *mid-sprint*, not a document they read once at the end. This skill is the answer to that — a re-runnable, visual status page instead of a report.

Thanks to **Joy Joshi**, who pushed for this to get built and shared some of the sprint dashboards he tracks regularly as a reference for what a genuinely useful mid-sprint view looks like.

## What it produces

A single `.html` file — no server, no build step, nothing to install to view it — containing:

- **Header** with the sprint name and an overall health badge (Green / Amber / Red), explained in plain language rather than as a black-box score
- **KPI row**: total issues, done, blocked/flagged, critical risk, scope added mid-sprint, spillover, highest priority, overdue, upcoming releases
- **Sprint Health** card: Done/In Progress/To Do breakdown, days left, time elapsed %, work complete %, scope change %
- **Burndown chart** — actual remaining work vs. an ideal guideline line
- **Assignee breakdown** — issue count donut + story points (done vs. remaining) bar chart
- **Upcoming releases / milestones** table
- **Lead Time vs. Cycle Time** — per-issue, sorted so the longest-running item is easiest to spot
- **Work Item Aging** — how long open issues have been sitting, bucketed
- **Flow & Predictability**, **Delivery Quality (DORA)**, **Team Health & Sustainable Pace**, and **Business Value Delivered** cards — populated when the data exists, and rendering an honest "not available yet" state (with a note on how to start tracking it) when it doesn't, rather than guessing
- **Executive AI Advice** — 3-6 grounded observations tied to numbers the dashboard actually computed, plus at most one combined item naming any tracking gaps as an opportunity, not a risk

## Where the data comes from

The skill pulls live from a connected Jira MCP tool by default. If Jira isn't connected, it looks (in order) for: an attached file, this session's connected knowledge base/project, Google Drive, the user's computer, or finally just asks — it never fabricates sprint data to produce *something*. It also generalizes to Asana, Monday.com, Linear, and ClickUp, and to GitHub/GitLab/Bitbucket/CircleCI/Jenkins for the Delivery Quality (DORA) card. See `SKILL.md` for the full field-mapping and degradation logic.

## Repo contents

```
sprint-summary-dashboard-skill/
├── SKILL.md                                  # the skill definition — read this first
├── assets/
│   └── dashboard_template.html               # the single-file HTML/Chart.js template every dashboard is built from
├── examples/
│   └── brightleaf-commerce-sample-dashboard.html   # a fully fictional sample output — open it directly in a browser
└── docs/
    └── dashboard-preview*.png                # README preview images
```

`assets/dashboard_template.html` has Chart.js **inlined directly in the file** (not loaded from a CDN), so any dashboard this skill produces renders correctly even with no internet access — a sandboxed preview pane, a locked-down network, wherever.

## Try the sample

Download [`examples/brightleaf-commerce-sample-dashboard.html`](examples/brightleaf-commerce-sample-dashboard.html) and open it directly in any browser — no setup required. It's built entirely from fictional data (company, team, tickets) so it's safe to share.

## Installing this as a Claude Skill

1. Download or clone this repository.
2. In Claude (Claude.ai, Claude Code, or Cowork), add `SKILL.md` and the `assets/` folder as a skill — the exact steps depend on which Claude product you're using; see [Anthropic's Agent Skills docs](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) for the current instructions.
3. Once installed, ask for a "sprint dashboard," "sprint summary," or "sprint status page" (or invoke it directly if your setup uses slash commands) and point it at your connected Jira, another tracker, or a sprint export file.

## License

MIT — see [`LICENSE`](LICENSE). Use it, fork it, adapt it for your own team's tools.

## Feedback

If you use this and hit a tracker, field mapping, or metric it doesn't handle well, open an issue — this was built to generalize past a single Jira setup, but real-world project configurations are endlessly creative.
