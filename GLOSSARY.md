# GLOSSARY: crux-growth-skills

Crux growth skills: free skills any brand installs in its own Claude that carry Crux craft, best run over its own Growth Brain. The brain ships mechanism, the plugin ships craft (mcp_brain ADR-0026).

> How to use: read this before planning or building in this project. A skill's own terms live inside that skill, at `plugins/crux-growth-skills/skills/<name>/references/glossary.md`, because the skill is all a client's agent reliably reads; this file holds only the terms shared across skills, and points at each skill's glossary. Definitions stay tight, one or two sentences, opinionated. No dates, PRD numbers or rollout status; point to the ADR instead. Budget: 80 words an entry, 400 lines a file.

## Shared terms

- **Lever**: one term that, with the others in its tree, rebuilds a KPI exactly; a volume (visits, new customers, spend) or an efficiency (conversion, order value, margin %). The growth equation's three are levers: new customers, returning customer orders and order value. Every skill says lever. _Avoid_: pillar (the docs site and the analysis framework pages still use it), factor, component.

- **Recommendation**: one specific change a skill proposes on its evidence: the lever it moves, its size in £ or KPI terms, the evidence, a confidence, and the metric to watch. In an action skill it also carries a Mode and goes through the Hand-off. _Avoid_: action, suggestion, next step, insight.

- **Action skill**: a skill whose run ends in Recommendations specific enough to make in a platform, closed by the Hand-off (audit-ads, optimise-budget, audit-retention, plan-stock). Its Hand-off can go straight on to making the changes, through a connector the session holds that can make changes in the platform. _Avoid_: execution skill, agentic skill.

- **Hand-off**: the close of an action skill: it asks what the user wants to do with the Recommendations, implement now, save them to the Handover file, or leave them. Implementing is done however the user and the agent decide: the agent makes the changes through a connector the session holds that can make changes in the platform, once the user confirms them, or the user makes them in the platform. _Avoid_: execution, push, apply step.

- **Next run**: the close of a run, after the Hand-off in an Action skill: when to run the skill again, scaled to the brand's data volume, and the prompt to paste into that session. Where a calendar connector is in the session it offers to add the date as an event carrying the prompt. _Avoid_: cadence reminder, schedule.

- **Mode**: how a Recommendation should go live. Switch (make it and watch the metric; always for new ads and formats), Split test (the platform's own A/B tool, for strategic paid changes, flow and campaign changes and landing pages, only where traffic reads a result) or Holdout (geo or brand-off, to measure incrementality). _Avoid_: test type, rollout.

- **Handover file**: the markdown file the Hand-off gives the user holding every Recommendation they saved, self-contained enough to act on in a later session or to pass to a teammate. The skill never reads it back. _Avoid_: plan, action log, backlog.

## Growth system

The skills that run a growth team's operating rhythm on its own Notion: plan, prioritise, build, capture. Their shared files (`context-load.md`, `notion-schema.md`, `principles.md`, the contracts, `experiment-scoping.md` and `wip-limits.md`) have one canonical copy in `shared/growth-system/`, synced byte for byte into each growth-system skill's `references/`, because a skill reads nothing outside its own folder.

- **Growth system**: the nine Notion databases (Teams, Objectives, Initiatives, Projects, Tasks, Issues, Decisions, Learnings, Insights) plus the skills that read and write them, shared by everyone on the brand's team. _Avoid_: growth OS, operating system (in a skill), workspace.

- **Growth system page**: the Notion home page `/setup-growth-system` always creates fresh, titled `Growth system`: the explainer, the four principles, each database and the Strategy map laid out under Plan, Do and Learn, and the Settings page. Built in a teamspace the user confirms, so the team shares it (ADR-0021). _Avoid_: Growth Hub (that is the Crux product the system later moves into), dashboard, parent page.

- **Settings page**: the child of the Growth system page titled exactly `Growth system settings`, maintained by `/setup-growth-system` and never edited by hand, holding every database ID and the `Schema version`. Every growth-system skill finds it by that title and addresses databases only through it, by filter, never by saved-view ID. _Avoid_: config, reference file, IDs file.

- **Team**: a row on Teams: a name, its `Members` (Notion people) and one `Lead`. Every Objective belongs to exactly one Team, which owns it; Initiatives, Projects and Tasks take theirs down the chain and hold none of their own. Setup starts with one, Growth; a whole-company plan is a Team called Company. _Avoid_: squad, department, pod, roster.

- **Objective**: where the team must get to in a quarter, the Objective of an OKR: qualitative, ambitious and memorable, with no number in it, such as "make repeat purchase our engine of growth". 2 to 3 per team, 3 to 5 for the whole company. Chosen by `/to-objectives` from the growth model's weakest steps and learnings, insights and issues; a row on Objectives. Aimed at a quarter, it often runs into a second. _Avoid_: goal, priority, strategy, OKR (the pair).

- **Key result**: an Initiative's own measurable outcome, the KR of an OKR, which is its title with the number in it ("Sign 4 new retainers"), aimed at by `Target`, `Target unit` and `Target date`; the `Key result` property holds only its baseline and how it is read; 3 to 5 initiatives, each with one key result, serve an Objective. _Avoid_: goal, KPI, target (that is the number inside it).

- **Growth model**: the brand's chain of steps from first contact to repeat purchase, with the conversion rate between each; the ecommerce lever tree by default, any funnel the user states otherwise (a B2B pipeline included). Its weakest steps are where Objectives come from. _Avoid_: funnel (one part of it), flywheel.

- **Strategy map**: the page under the Growth system page holding one section per quarter: that quarter's Growth model snapshot, its weakest steps and links to its Objectives. Older quarters stay below, unedited. _Avoid_: plan, roadmap, OKR doc.

- **Schema version**: the number on the Settings page saying which schema the brand's databases carry. A skill that needs a newer one stops and says to re-run `/setup-growth-system`, which only ever adds. _Avoid_: migration, upgrade.

- **Initiative**: a workstream that moves one Objective, named as its one Key result and carrying an owner, and matched on re-plan by its `INI-n`; 3 to 5 serve each Objective. Its page body is the plan its Projects inherit. Projects hang from it. _Avoid_: epic, theme, bucket, AOB.

- **Carry**: at a quarter's start, keeping an Objective or Initiative for the new quarter by adding it to the row's `Quarter`, instead of marking it Done or Dropped. One row keeps its whole history. _Avoid_: roll over, duplicate, re-create.

- **Project**: a row on Projects carrying the whole context of one piece of work, once, so no task under it restates it; hangs from one Initiative. _Avoid_: card, epic.

- **Task**: a row on Tasks, the Kanban board: the action somebody, or Claude, actually does. `Type` is Task or Experiment; a Task hangs from a Project, from an Initiative directly, or from nothing (standing work). _Avoid_: card, ticket, to-do.

- **Experiment**: a Task of `Type` Experiment, the only kind carrying a hypothesis, an ICE score and an `Outcome`; wins count experiments only. _Avoid_: test card, idea.

- **Decision**: a choice you comply with or breach, with what it rules out. Never edited into another decision: a replacement supersedes it. _Avoid_: ruling, policy.

- **Learning**: something we concluded and could be wrong about, rated on the evidence ladder (Proven, Validated, Directional, Anecdotal). _Avoid_: insight (that is what customers say), finding.

- **Insight**: something customers say, banked verbatim, one row per recurring thing. _Avoid_: learning, quote log, interview.

- **Issue**: an open problem nobody has the answer to yet, ranked on Impact × Urgency. Solving one creates Tasks or a Decision; it never becomes one. _Avoid_: blocker, risk, ticket.

- **Ready**: a Task at `Status` Not started: prioritised and waiting to be pulled into In progress; the Tasks board's equivalent of a Project at `Prioritised`. _Avoid_: backlog (that is Idea), to do, queued.

- **WIP limit**: the cap on work in flight: Projects at `Prioritised` or In progress at most 4 for each Team, and Tasks In progress at most 4 per person. Any skill moving a card past one warns and goes ahead on the user's yes; it never blocks. _Avoid_: capacity, sprint.

- **Context load**: the opening reads a planning skill makes before proposing anything: Active decisions, Active learnings, Insights and open Issues on the subject, and the Initiative served. It names what it read and flags any Decision the proposal would breach. _Avoid_: context pull, research step.

## Skill glossaries

- `audit-ads`: [`audit-ads/references/glossary.md`](plugins/crux-growth-skills/skills/audit-ads/references/glossary.md) (CAC, Account blend, Peak CAC, Eligibility floors, Ramping, Low efficiency, Improving, Fatigued, Fatiguing, Winner, Healthy, Pause, Refresh, Iterate, Keep, Minimum live ads, Awareness campaign, Lead campaign, Reported ad, Source, Brain line, Judged spend share, Unattended run).
- `plan-black-friday`: [`plan-black-friday/references/glossary.md`](plugins/crux-growth-skills/skills/plan-black-friday/references/glossary.md) (the windows, Lift, Target test, Last-year level, Lever gap, Scenario, Daily phasing, Discount ceiling, Source, Brain line, Black Friday plan).
- `audit-landing-pages`: [`audit-landing-pages/references/glossary.md`](plugins/crux-growth-skills/skills/audit-landing-pages/references/glossary.md) (Find, Audit, Brand guardrails, Page type, Benchmark, Revenue at stake, Orders at stake, Underperforming page, Non-sale page, Leaking step, Page inventory).
- `diagnose-performance`: [`diagnose-performance/references/glossary.md`](plugins/crux-growth-skills/skills/diagnose-performance/references/glossary.md) (Success KPI, Current period, Comparison period, Period timezone, Good direction, Lever, Lever tree, Source, Contribution, Main driver, Also large, Offset, Drill-down, Cause, Recommendation, Check-first, Brain line, Performance diagnosis).
- `plan-ad-volume`: [`plan-ad-volume/references/glossary.md`](plugins/crux-growth-skills/skills/plan-ad-volume/references/glossary.md) (Viable ad, Viable share, Viable share target, Viable ad stock, Launched ad, Survival curve, Recent fit, Viable lifespan, Hit rate, Days viable per hit, Healthy lifespan, Spend per viable ad, Days to clear Ramping, Self-check, Ad stock check, Lever, Lever best, Limiting factor, On the table, Worn out now, Wearing out, Current pipeline, Budget, Steady-state number, Roadmap, Catch-up, Stay-level launches, Gap launches, Growth launches, Expected to work, Ads to launch, Live-by, Format, Format split, Roadmap file, Awareness campaign, Lead campaign, Source, Unattended run, Brain line, Creative deep dive, How it's worked out, Page label, Spend bar, Viable spend per hit, Creative score, Evergreen ad, Evergreen share, Spend degradation, Viable after week 1, Top-5 concentration, Low-spend rate, Outlier, Outlier rate, Top-10 turnover, Expected outliers a month, Weakest point, What it's worth, Production budget, Name coverage, Next run).
- `review-month`: [`review-month/references/glossary.md`](plugins/crux-growth-skills/skills/review-month/references/glossary.md) (Monthly performance review, Section, Action title, Brain slot, Brain line, Share toggle, Current period, Comparison period, Source, Month context, Focus question, Recommendation, Next month, Last month's actions, Unattended run, Margin rung, Discount rate, Discount depth, New customer, CAC, Active customer, Lapsed customer, LTV, Unknown row).
- `setup-growth-system`: [`setup-growth-system/references/glossary.md`](plugins/crux-growth-skills/skills/setup-growth-system/references/glossary.md) (Change list, Difference, Page text item, Growth row, Prefix fallback).
- `to-objectives`: [`to-objectives/references/glossary.md`](plugins/crux-growth-skills/skills/to-objectives/references/glossary.md) (the quarter, Objective count, Last quarter's Objectives, Quarter's existing Objectives, Cold start, Rate, Comparison, Estimated, Weakest step, Altitude test, Candidate Initiative, Round, Frontier, Brain line).
- `to-initiatives`: [`to-initiatives/references/glossary.md`](plugins/crux-growth-skills/skills/to-initiatives/references/glossary.md) (the quarter, the quarter's Objectives, Carried Objective, Carry review, Dropped Initiative, Live row, Weakest step, Candidate Initiative, Candidate mark, Lagging Key result, Feeder, Level test, Named gap, Class, Unsourced, Rename, Round, Frontier).
- `to-projects`: [`to-projects/references/glossary.md`](plugins/crux-growth-skills/skills/to-projects/references/glossary.md) (Source, Loose idea, Live Project, Grounded, Surface, Size signal, Split, Stub Project, Fully scoped, Sequence, Open question, Round, Frontier).
- `to-tasks`: [`to-tasks/references/glossary.md`](plugins/crux-growth-skills/skills/to-tasks/references/glossary.md) (Cut, Drafted Task, Matched Task, Unmatched Task, Gap, Blocker, Run order, Verdict date, Sitting, Round, Frontier).
- `prioritise`: [`prioritise/references/glossary.md`](plugins/crux-growth-skills/skills/prioritise/references/glossary.md) (In flight, Room, Stale card, Unexplained block, Stranded Task, Candidate, Pull, Rank, Over-limit move, Card to finish first, Proposal).
