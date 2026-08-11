---
name: "sprint-summary-dashboard"
description: "Builds a live, single-file HTML Sprint Summary Dashboard — Jira-style KPI tiles, sprint health, burndown, assignee pie/story-point charts, upcoming releases, lead-time-vs-cycle-time, work-item aging, and an Executive AI Advice panel of risks/improvements. Use whenever a PM, Scrum Master, or exec asks for a 'sprint dashboard', 'sprint summary', 'sprint status page', wants to see how the current sprint is doing, asks to visualize/chart sprint data, or references Jira gadgets (burndown, sprint health, cycle time) even without saying 'dashboard'. Defaults to the active sprint; falls back to the most recently closed sprint if none is active; runs a named sprint if the user specifies one. Pulls live from Jira via MCP where connected, else asks the PM or reads a provided export. Companion to sprint-planning-generator/sprint-report-generator (those produce Word docs at sprint start/end) — this produces a visual, re-run-able status page for checking in mid-sprint."
---

# Sprint Summary Dashboard

This skill builds the artifact a PM or Scrum Master actually wants to glance at mid-sprint — not
a document to read, a dashboard to scan. It follows the shape of a native Jira dashboard (Current
Sprint Details, Sprint Health, Sprint Burndown, assignee breakdowns, Cycle Time vs. Lead Time)
but adds the things a real Jira dashboard doesn't compute for you out of the box: an overall health
verdict, work-item aging, and an **Executive AI Advice** panel that reads the data the way a
principal PM would and tells the reader what's actually worth worrying about.

Unlike `sprint-report-generator` (a point-in-time Word doc written after the sprint closes) or
`sprint-planning-generator` (a planning-time doc and tracker), this skill is meant to be **re-run
often, mid-sprint** — every stand-up, every check-in — so treat "run it again tomorrow and the
numbers should just update" as a first-class requirement, not an afterthought.

## Step 0: which sprint is this dashboard for?

Resolve the target sprint in this order, and don't skip a tier just because it's more convenient
to ask than to check:

1. **A currently active (in-progress) sprint on the relevant board.** Query for it (JQL
   `sprint in openSprints()` scoped to the project/board, or the board's active-sprint state if
   your Jira MCP tools expose one). If the PM's project has multiple boards, ask which board only
   if it isn't obvious from context (a project mentioned earlier in the conversation, or one
   already used by `sprint-planning-generator`/`sprint-report-generator` for this PM).
2. **If no sprint is currently active**, fall back to the **most recently closed sprint** on that
   board (JQL `sprint in closedSprints()`, sorted by end date, most recent first). Say so plainly
   in the dashboard's subtitle so nobody mistakes a closed-sprint dashboard for a live one — e.g.
   "No sprint is currently active — showing the most recently closed sprint."
3. **If the user names a specific sprint** ("build the dashboard for Sprint 8", "show me last
   month's sprint"), use that sprint regardless of whether it's active or closed — an explicit
   name always wins over the active/closed fallback logic above.

Whichever tier resolves, get that sprint's real boundary dates from the Sprint entity itself
(`startDate`/`endDate`/`completeDate`) rather than inferring them from issue-level Start/Due
date fields — the same distinction `sprint-planning-generator` and `sprint-report-generator` make,
and for the same reason: issue-level dates are per-ticket planning fields, not the sprint
container's real calendar.

## Step 1: locate the data

**Check for a connected Jira MCP tool first** (search available connectors/tools). This is the
primary and preferred source — everything below assumes Jira unless it isn't connected for this
PM's project. If Jira isn't connected, this dashboard is still buildable from a spreadsheet — see
the section immediately below — don't tell the PM the dashboard requires Jira.

**Working from a CSV/Excel export instead of live Jira.** A PM asking for this dashboard doesn't
always mean a live Jira connection is available or wanted — sometimes the sprint data lives in a
spreadsheet already, on Google Drive or on the PM's own computer. Look in this order before asking:

1. **An attached/uploaded file** — if the PM already gave you one, use it.
2. **This session's attached Claude Project (or equivalent persistent knowledge store), if any** —
   check it before asking a human anything; it's a zero-cost look. A `<Project> Capacity & Velocity
   Tracker.xlsx` from `sprint-planning-generator`/`sprint-report-generator`, a past sprint report, or
   any doc that plausibly holds current sprint data belongs here. This is a different thing from
   Google Drive below — it's the project/knowledge base this session itself is attached to, if the
   environment has one.
3. **Google Drive**, if a Drive MCP tool is connected — search for a filename that plausibly matches
   the project or sprint name before asking the PM to hunt it down themselves.
4. **The PM's computer**, if a device bridge is connected — list the likely folder (Downloads, or
   wherever they mentioned) rather than asking them to describe the exact path from memory.
5. **Ask directly** only once all of the above have genuinely turned up nothing — and when you do,
   ask for the file itself (or its location), or offer to take the raw sprint numbers directly in
   chat as a last resort, rather than leaving the PM to guess what you need. Never fabricate a
   sprint name, dates, or issue data to produce *something* rather than asking — an invented
   dashboard is worse than no dashboard, because it looks trustworthy without being true.

Read whatever file you find **fully**, not a preview window — a dashboard built from the first 50
rows of a 200-row export will under-report every KPI. Column names vary a lot across exports; map
loosely rather than requiring exact matches — a column like "Key"/"Issue key"/"ID" is the issue key,
"Points"/"Story Points"/"Estimate" is the story-point field, "Assignee"/"Owner" is the assignee, and
so on for Status, Priority, Severity, Created, Due Date, Sprint, Fix Version/Release, and
Flagged/Blocked. If a column you need genuinely isn't in the file (most exports have no status-change
history, for instance), don't guess it from other columns — see the next paragraph.

**What a flat export can't give you, and what to do about it.** A live Jira connection exposes each
issue's full changelog; a point-in-time spreadsheet usually doesn't. Cycle time, precise scope-added/
spillover detection, and a multi-day burndown history are the metrics most likely to be missing.
Handle each degradation honestly rather than approximating silently:

- **No changelog for cycle time** — if the export has no status-transition dates, use created-to-now
  (or created-to-resolved, if a Resolved column exists) as Lead Time and leave Cycle Time blank/marked
  approximate for that issue rather than inventing an in-progress date. If the PM has even a rough
  supplementary export of status-change dates, prefer that over guessing.
- **No sprint-history for scope-added/spillover** — if the file only shows each issue's current
  sprint, not its history, you can't distinguish "added mid-sprint" from "planned from day one." Ask
  the PM directly for these two counts if they know them offhand, or omit the KPI tiles rather than
  computing a plausible-looking but fabricated number.
- **No daily snapshots for the burndown chart** — plot what you can (today's actual-remaining point
  against the ideal guideline line) rather than fabricating a multi-day trend that was never recorded.
- **No multi-sprint history for the Predictability trend** — same rule as the live-Jira path: a
  single bar for the current sprint is honest; five invented prior bars are not.

Note in the dashboard's Executive AI Advice panel when a metric had to degrade this way (see Step 5)
— that's a tracking-maturity opportunity worth naming, not something to paper over.

**Field discovery — do this once per project, then reuse it.** Jira instances vary in which fields
are custom vs. built-in. Before pulling data, confirm:

- **Story Points** — usually a custom field (`customfield_XXXXX`); confirm via the issue type's
  field metadata rather than assuming an ID. If a project has no story points at all, fall back to
  an hour-estimate or logged-time field for the story-point-shaped metrics (segmented bar, burndown
  y-axis, story-points-by-assignee chart) the same way `sprint-report-generator`'s estimation
  waterfall does, and label the dashboard's axis/units accordingly (e.g. "Hours" instead of "Story
  Points") rather than silently mislabeling hours as points.
- **Sprint field** — team-managed projects usually expose sprint membership directly; company-managed
  projects may use a custom Sprint field. This field's *history* (not just current value) is what
  tells you whether an issue was added mid-sprint (scope creep) or carried over from a prior sprint
  (spillover) — see Step 3.
- **Epic Link** — `parent` on team-managed projects, a custom "Epic Link" field on company-managed
  ones. Used for the Upcoming Releases section if releases are epic-scoped rather than
  Fix-Version-scoped.
- **Priority** — built-in field; treat "Highest"/"Blocker" as the highest tier for the
  Highest-Priority KPI.
- **Severity** — check for a dedicated Severity field (common on bug-tracking-heavy projects,
  distinct from Priority). If none exists, use Priority's top tier as the stand-in for "critical
  risk by severity" and say so in the dashboard rather than inventing a severity scale that isn't
  actually configured.
- **Flagged / blocked** — Jira's native flag is usually a field literally called "Flagged" with a
  value like "Impediment." Also check issue links for an unresolved "is blocked by" relationship —
  a project can have blocked work without anyone using the flag. An issue counts as blocked if
  *either* signal is present; note in the advice panel if you find blocked work with no flag set
  (that's a process gap worth naming, not silently correcting).
- **Fix Version / Release** — for the Upcoming Releases section. If a release date isn't attached
  to the version itself, ask the PM rather than guessing one from the sprint end date.

Don't re-derive any of this from scratch if `sprint-planning-generator` or `sprint-report-generator`
already cached field IDs for this same project — reuse what they found.

**Working from Asana, Monday.com, Linear, ClickUp, or another tracker instead of Jira.** Everything
above is written against Jira's vocabulary because it's this org's most common case, but the
underlying pattern — find the field that plays this role, confirm it via the tool's own metadata
rather than assuming, ask if it's genuinely ambiguous — holds regardless of which tracker is
connected. A few things worth knowing going in, since the vocabulary shift trips people up more than
the actual logic does:

- **Sprints aren't universal.** Linear and ClickUp have native cycles/sprints much like Jira's.
  Asana and Monday.com generally don't — a team simulates a sprint with a project section, a
  saved view/filter, or a recurring board column, and "sprint start/end" may live in a custom field
  or the section's own date range rather than a first-class sprint object. Ask the PM how their team
  actually delimits a sprint if it isn't obvious from the board structure — don't assume a Jira-shaped
  sprint entity exists just because the PM used the word "sprint."
- **Story points are even less standardized outside Jira.** Asana and Monday.com usually carry them
  (if at all) as a plain custom number field with a name the team chose themselves — check the
  board's actual column/field names rather than searching for something literally called "Story
  Points."
- **Sprint-field *history* (for scope-added/spillover) is the thing most likely to not exist at
  all** outside Jira and Linear — Asana/Monday.com's activity logs can sometimes reconstruct it (when
  a task was moved into the current sprint's section/view), but it's often genuinely unavailable.
  Treat this the same as the flat-export case two sections up: ask the PM, or omit the KPI, rather
  than fabricate a mid-sprint-add count from a tool that never recorded one.
- **Everything else transfers directly** once you've found the equivalent field: status categories,
  assignee, priority, due dates, and labels/tags (for flagged/blocked) exist in some form in every
  mainstream tracker, and the KPI/chart logic in Step 2 doesn't care which tool the values came from.

The same applies on the code-hosting side for the Delivery Quality card — GitHub, GitLab, Bitbucket,
CircleCI, Jenkins, or whatever this org's actual CI/incident tooling is, the DORA figures live in
deployment and incident history regardless of vendor, so look for whatever's connected rather than
assuming GitHub specifically.

## Step 2: compute the metrics

Pull every issue currently in the resolved sprint (Step 0), plus enough surrounding history
(changelog / status-transition timestamps, and the sprint field's history) to compute the metrics
below. Read a full issue list, not a capped preview — a dashboard that silently drops issues past
some arbitrary "first 50" cutoff will mislead exactly the people relying on its totals.

**KPI row** (Step 3 of the visual spec below draws from these):

- **Total Issues** — count of all issues in the resolved sprint.
- **Done** — count with a Done-category status.
- **Blocked / Flagged** — count matching the blocked/flagged definition above.
- **Critical Risk** — count at the top Severity (or Priority-as-fallback) tier that are still open.
- **Scope Added** — issues whose sprint-field history shows they were added *after* the sprint's
  start date (this is the standard "scope creep" figure — same definition
  `sprint-report-generator` uses for "Added Mid-Sprint").
- **Spillover Risk** — issues in this sprint whose sprint-field history shows they were also present
  in a *previous* sprint that closed without them — i.e., carried-over work. For an active sprint
  this is a leading risk indicator ("this many items are already repeat carries"); for a closed
  sprint it reconciles with that sprint's actual spillover count.
- **Highest Priority** — open issues at Priority = Highest/Blocker.
- **Overdue** — open issues whose Due Date has passed.
- **Upcoming Releases** — count of Fix Versions/milestones with a release date inside the next 30
  days (independent of whether they're tied to this sprint specifically — leadership wants to see
  what's coming, not just what this sprint touches).

**Sprint Health card:**

- Segmented bar: sum of story points (or hours, per the fallback above) in Done / In Progress /
  To Do status categories. "In Progress" here means any non-Done, non-To-Do status (Jira's own
  Sprint Health gadget bundles In Review, QA, etc. into this middle segment — don't split it out
  into a dozen tiny slices).
- Days Left — sprint end date minus today (0 if closed).
- Time Elapsed % — (today − sprint start) ÷ (sprint end − sprint start), clamped to 0-100%.
- Work Complete % — Done story points ÷ total committed story points (current scope, not
  original commitment — that distinction is what Scope Change % below is for).
- Scope Change % — (current total SP − SP committed at sprint start) ÷ SP committed at sprint
  start. Positive means scope grew; show the sign.
- Highest Priority count and Flagged/Blocked count — same figures as the KPI row, repeated here
  because this is the card a Scrum Master actually watches stand-up to stand-up.

**Burndown chart:** actual remaining story points (or hours) per day of the sprint so far, plotted
against an ideal straight-line guideline from committed SP to zero. Use the sprint's real
start/end dates for the x-axis regardless of weekends — Jira's own burndown gadget shades
non-working days rather than compressing the axis around them, and that's the more honest picture
of pace. Don't fabricate a future trend line past today's date — stop the "actual" series at
today and let the guideline line carry the rest of the chart uncontested.

**Assignee charts:** for each assignee (fold anyone past ~8 people into an "Other" bucket — the
dataviz categorical palette this template uses caps meaningfully distinguishable series around
there), issue count (for the pie/donut — Chart.js's tooltip callback in the template already
computes % of total on hover, so you only need to supply raw counts) and story points split into
Done vs. Remaining (for the bar chart). Sort assignees by total issues descending so the chart
reads the same priority order a reader would scan in.

**Upcoming releases:** every Fix Version/milestone with a target date, sorted by date ascending.
Status is "On Track" if current scope's completion pace would hit the date, "At Risk" if behind
pace but not yet past due, "Delayed" if past due and incomplete, "Done" if released. If a version
has no target date recorded, ask the PM rather than omitting it silently — a release with no
date is itself worth surfacing, not hiding.

**Lead time vs. cycle time:** for every issue touched this sprint (not just Done ones — an item
still In Review has a cycle time so far, which is exactly the kind of thing worth surfacing),
compute Lead Time (created → now/Done) and Cycle Time (entered an active/in-progress-type status
→ now/Done) in days from the issue's changelog. **Sort descending by cycle time** — the issue
that's been actively worked longest without finishing goes at the top, which is exactly what a
Scrum Master scanning this list is looking for. Note in the dashboard (a short caption, not a
lecture) that lead time is usually much larger than cycle time by construction — it includes
backlog wait time — so don't be alarmed if the lead-time bars dwarf the cycle-time bars in the
chart; the paired table underneath carries the exact numbers for anyone who wants them.

**Work item aging:** for every currently-open issue, days since creation, bucketed into 0-30,
31-60, 61-90, 91-180, and >180 days. This is deliberately about *open* items only — a Done issue
isn't "aging," it's finished.

**Flow & Predictability card:** Throughput is the count of issues closed this sprint — deliberately
size-agnostic, so pair it with the story-point view rather than replacing it (a team can hold
velocity steady while throughput drops if remaining work concentrates into fewer, larger items,
which is itself worth noticing). Flow Efficiency is active work time divided by total lead time,
averaged across issues closed this sprint — active time being the span(s) an issue actually spent
in an in-progress-type status, total lead time being created-to-done. A low number (many teams sit
in the 15-30% range) usually means queueing/handoff delay, not slow work, so don't editorialize it
as a productivity problem in the advice panel without other evidence. The Predictability trend
(committed vs. completed story points, last ~6 sprints including this one) needs sprint history
beyond just the current sprint — pull each prior sprint's committed-at-start and completed figures
from the `<Project> Capacity & Velocity Tracker.xlsx` if `sprint-planning-generator` or
`sprint-report-generator` already maintains one for this project (reuse it rather than
recomputing), or from each prior sprint's own Sprint entity/issue history if no tracker exists yet.
Leave the current sprint's `completed` value as `null` in the trend if it hasn't closed — don't
guess a final number for work still in flight.

**Delivery Quality (DORA) card:** deployment frequency, lead time for changes (commit → production),
change failure rate, MTTR, and escaped defects. This data usually lives in CI/CD or an incident
tracker, not the task tracker — check for whatever's connected (GitHub, GitLab, Bitbucket, CircleCI,
Jenkins, an incident tool, whatever this org actually uses; the same sources `sprint-report-generator`
pulls its DORA section from) and reuse whatever it already found for this project. If nothing's
connected, **set `dora.available` to `false` with a short `note` explaining what's missing rather
than estimating these figures** — a fabricated deployment frequency is worse than an honest "not
available," since a wrong number here reads as a claim about production stability that nobody
actually verified.

**Team Health & Sustainable Pace card:** a 1-5 team-pulse trend and actual (not planned) overtime
hours, both tracked sprint-over-sprint rather than as a single score — the trend is the signal, not
any one sprint's number. Neither of these lives in Jira. Ask the Scrum Master directly (a quick "how
did the team feel this sprint, 1-5, and did anyone work meaningfully over on this one?" is enough),
or read it from wherever the team already records retro check-ins if such a place exists. If neither
is available, set `teamHealth.available` to `false` with a note — don't infer team morale from
ticket velocity or invent a number to fill the chart.

**Business Value Delivered card:** this is the one number on the dashboard that answers "so what"
for an audience that doesn't track story points. It only works if shipped work is already tagged
with an expected dollar impact somewhere — story points measure effort, not value, so there's no
way to derive this from Jira's built-in fields alone. Check for a custom field on epics (something
like "Business Value" or "Revenue Impact"), or a companion register the PM already keeps (a simple
spreadsheet mapping epic → expected revenue uplift, cost avoidance, or efficiency hours saved ×
loaded rate). If one exists, sum the tags on issues/epics that reached Done this sprint and list the
top few by name in `breakdown` so the total is traceable rather than a bare figure. **If nothing
like this exists yet, set `businessValue.available` to `false`** — the template always renders the
`methodologyNote` in that state, so the dashboard itself teaches the PM how to start tracking it
next sprint rather than silently omitting the card. Never estimate a dollar figure from story
points or issue counts; an invented number here is the fastest way to lose an executive's trust in
the whole dashboard.

## Step 3: score overall sprint health

Compute one of **Green / Amber / Red** for the header badge. This is meant to be explainable in one
sentence to an executive who has never opened Jira, so keep the logic legible rather than a black-box
weighted score:

- **Red** if any of: a Highest/Blocker-priority issue is also blocked/flagged; Work Complete % trails
  Time Elapsed % by more than ~20 points with 3 or fewer days left; or a critical-severity issue is
  both open and overdue.
- **Amber** if any of: Work Complete % trails Time Elapsed % by 10-20 points; Scope Change % exceeds
  ±15%; any issue is flagged/blocked; or any issue is overdue (short of the Red overdue-and-critical
  combination above).
- **Green** otherwise.

State the one or two reasons behind whichever verdict you land on somewhere in the Executive AI
Advice panel (Step 5) — a badge that just says "Amber" with no explanation is far less useful than
one a reader can trace back to "27% complete at 22% time elapsed, two items blocked."

## Step 4: build the HTML

Use **`assets/dashboard_template.html`** as the starting point — don't rebuild this layout from
scratch each run. It's a genuinely self-contained single file — Chart.js itself is inlined directly
into the `<script>` tag, not loaded from a CDN, along with all CSS/JS — already wired for every
section above, following this company's data-visualization
conventions (categorical/status color roles, accessible contrast, hover tooltips, thin marks with
rounded bar ends) so the visual language stays consistent across every dashboard this skill ever
produces.

**Read the template, then replace the entire `const DATA = { ... };` object** (search for the
`DATA CONTRACT` comment) with the real computed values from Steps 2-3 — keep every key name
exactly as given; the render code beneath it binds to those exact paths and a renamed or
restructured key will silently break a section rather than erroring loudly. Everything else in the
file — header text, KPI tiles, all chart initialization — reads from that one object, so filling it
in correctly is the entire job; don't hand-edit the HTML/CSS/chart code itself unless you're fixing
an actual bug in the template unrelated to this sprint's data.

A few specific binding notes:

- `meta.healthStatusKey` must be exactly `"green"`, `"amber"`, or `"red"` (lowercase) — this drives
  both the badge color and its CSS selector.
- `cycleLead` must already be sorted descending by `cycleTimeDays` before you write it — the
  template renders it in the order given, it does not re-sort.
- `advice[].tier` must be one of `"critical"`, `"serious"`, `"warning"`, `"good"`, or
  `"opportunity"` — these map to the status icon/color, so an unrecognized tier renders with no
  icon. Use `"opportunity"` specifically for tracking-gap items (see Step 5) — it reads to the PM
  as "here's something worth setting up," not "something is wrong with this sprint," and mixing the
  two together makes both harder to act on.
- `dora.available`, `teamHealth.available`, and `businessValue.available` each default to `false`
  in the template. Only flip one to `true` once you actually have real figures for it — the card
  renders a plain-language "not available" note (plus, for Business Value, the methodology note)
  when `false`, which is the honest and correct empty state, not a bug to work around.
- **Don't replace the inlined Chart.js `<script>` block with a CDN `<script src="...">` tag**, and
  don't remove it. An earlier version of this template loaded Chart.js from a CDN, and every
  chart came up blank whenever the dashboard was opened somewhere without live internet access to
  that CDN — a sandboxed preview pane, a locked-down corporate network, or just no connectivity at
  the moment someone opened the file. Charts silently render empty in that failure mode (the
  console shows `Chart is not defined`, but nothing on the page itself signals a problem), so it's
  an easy bug to ship without noticing. Inlining the ~200KB library cost is worth paying for a
  dashboard that's guaranteed to render regardless of where or how it's opened.

After filling in the data, actually open/render the file (or take a screenshot) and look at it
before calling the dashboard done — check that no section shows an empty chart because a `DATA`
array was left empty, that the health badge color matches the verdict from Step 3, and that
percentages in the Sprint Health card sum sensibly (Done + In Progress + To Do segments should
equal current total scope). If you have a way to render with network access disabled (or just to
check the browser console for a `Chart is not defined` error), do that too — that specific failure
renders every chart card blank with no other visual sign anything is wrong, so it's worth a
deliberate check rather than assuming the file that looked fine in your own render will look fine
wherever the recipient opens it.

## Step 5: Executive AI Advice

This is the section that makes the dashboard more than a Jira screenshot. Write 3-6 items about
this sprint's actual data (plus, per below, at most one or two more for genuine tracking gaps),
each grounded in a number the dashboard actually computed
— never a generic Scrum platitude with no data behind it. For each item, give the observation and,
in the `why` field, the one-sentence reason it matters or what to do about it. Draw the same
principal-PM lens `sprint-report-generator` uses in its AI-Assisted Development Note: tie a
suggestion to the Scrum pillar or value it serves when that connection is real (a WIP limit on a
backed-up review column is a **Focus**/**Commitment** move; naming an unowned risk openly is
**Openness** and **Courage**) — but don't force the framing where it doesn't fit.

Good inputs for this section: the health-score reasoning from Step 3, any concentration risk (one
assignee carrying an outsized share of remaining story points), a pile-up in an in-between status
(In Review/QA) that calls for a WIP limit rather than a Definition-of-Done conversation (same
guidance `sprint-report-generator` gives), a release at risk given current pace, an aging item that
predates the sprint by a wide margin, or — when the news is genuinely good — a `good`-tier item
saying so plainly rather than manufacturing a risk to fill the section. A dashboard that always
finds something to worry about, even in a healthy sprint, trains its reader to stop trusting it.

**When a card came up "not available," say so here too — as an opportunity, not a risk.** Every
time `dora.available`, `teamHealth.available`, or `businessValue.available` ends up `false` (or a
flat-export/other-tracker degradation from Step 1 forced a metric to be approximated or omitted),
add one `"opportunity"`-tier item covering it, with a short, concrete `why` on how the team could
start capturing it — not a lecture, just the next step:

- DORA not available → *"Delivery Quality isn't populated — connecting this project's GitHub/GitLab
  (or wherever CI runs) would surface deployment frequency and change failure rate automatically."*
- Team Health not available → *"Team pulse and overtime aren't tracked yet — a 30-second 1-5
  check-in at the end of each retro is enough to start a trend line."*
- Business Value not available → *"No epic carries a $ value yet — even a rough T-shirt-sized tag
  (S/M/L → e.g. $5k/$25k/$100k) at planning time would let this card total up automatically."*
- A flat-export/other-tracker degradation (e.g., cycle time approximated because no changelog was
  available) → name the specific gap and, if there's an obvious fix (connecting Jira live instead of
  re-exporting each time, turning on a tracker's activity log), say so.

**Write at most one opportunity item total, even if multiple cards are unavailable** — if two or
three things are missing, fold them into a single item that names each briefly rather than giving
each its own bullet (e.g. *"Three cards aren't populated yet — Delivery Quality, Team Health, and
Business Value — because this project has no CI/CD connection, no pulse/overtime tracking, and no
$-value tags on epics. Wiring up even one of these would be worth doing before next sprint."*). A
one-per-gap checklist crowds out the risk items above it and reads as padding by the third bullet;
one line naming the honest state of tracking maturity does the same job better. If every card is
fully populated this run, skip this category entirely rather than inventing a gap that doesn't
exist.

## Naming, delivery, and re-runs

Name the output `<Sprint Name> Dashboard.html` (e.g. `Sprint 10 Dashboard.html`). Because this
dashboard is meant to be checked repeatedly through the life of a sprint — not a one-off snapshot
— treat it as a living artifact rather than a disposable file: if the environment supports
persisting an HTML artifact for later revisiting (Cowork's artifact gallery, or wherever this
session's conventions point), do that instead of only handing over a static file, and update the
same artifact in place on the next run rather than creating a new one per check-in. If no such
mechanism is available, deliver the file directly and note that re-running the skill regenerates
it with current numbers.

If a project already has a `<Project> Capacity & Velocity Tracker.xlsx` from
`sprint-planning-generator`/`sprint-report-generator`, this skill doesn't need to write to it —
this dashboard is a read-only, point-in-time view, not part of that running record. Do cross-check
against it where useful (e.g. the sprint's committed SP at start, for Scope Change %) rather than
recomputing something that tracker already holds authoritatively.

## What this skill deliberately does not do

- It does not default to the most recent sprint by *date* when none is active — it specifically
  looks for a currently active sprint first, then the most recently *closed* one, and only uses a
  sprint the user didn't name if neither of those requires asking.
- It does not infer sprint boundary dates from issue-level Start/Due date fields when the Sprint
  entity's own dates are available.
- It does not silently relabel an hours-based estimate as "story points" (or vice versa) — if a
  project has no story points, the dashboard's axis labels say "Hours" and note the fallback.
- It does not cap how many issues it reads to compute a total — every KPI is a full count, not an
  estimate from a preview window.
- It does not fabricate a burndown trend past today's date, or a release date that wasn't actually
  recorded anywhere.
- It does not treat a pile-up in In Review/QA as a Definition-of-Done problem by default — that's
  a WIP-limit/flow conversation unless a DoD genuinely doesn't exist.
- It does not fill the Executive AI Advice panel with generic best-practice filler that isn't tied
  to a number the dashboard actually computed, and it does not manufacture a risk when the sprint
  is genuinely healthy.
- It does not rebuild the HTML/chart layout from scratch each run — it starts from
  `assets/dashboard_template.html` and replaces the data object, so every dashboard this skill
  produces looks and behaves consistently.
- It does not estimate DORA metrics, team pulse/overtime, or a business-value dollar figure when
  the real data isn't available anywhere — those cards render an honest "not available" state
  (with, for Business Value, a note on how to start tracking it) rather than a plausible-looking
  guess. A wrong number on any of these three reads as a verified claim to an executive reader, so
  the cost of a bad guess is much higher than the cost of an empty card.
