# Page layout

The two pages this skill writes content to, with their headings fixed so two brands' systems read
the same and an empty heading stays visible. Terms are in `growth-system-glossary.md`. The
Settings page is not here: its content is "The Settings page" in `notion-schema.md`.

## The Growth system page

Titled `Growth system`, with its icon from `notion-schema.md`. Body, in this order, in the user's Notion (headings are
second-level). Build it from Notion's own blocks (callouts, columns, dividers), so it reads as a home
page rather than a document. Notion has no grid block: a two-by-two grid is two columns of two
callouts each. Where the connector cannot make a callout or a column, write the same text as plain
paragraphs in the same order; nothing is dropped.

**Opening callout, no heading,** icon 🌱, grey background: "The growth system: how this team plans, runs and learns from its growth work. The skills read and write it, so everyone's session starts from what the team has already decided and learned."

**## How it fits together**

This section is setup's own: a repair finds where it differs from this layout and rewrites it (steps 3
and 6 of `SKILL.md`), so write it exactly as here.

One callout, icon 🪜, blue background, holding the hierarchy line in bold: "**Team → Objective → Initiative → Project → Task**". Each of the five names is a plain text link to its database, by the IDs in the Settings page block: Team to the Teams database (`teams_database`), Objective to the Objectives database (`objectives_database`), never the Strategy map.

Under the callout, a table with its header row on, its rows in this order and its text verbatim.
Each Component cell is the component's name in bold, as a plain text link to its database or page
by the IDs in the Settings page block (the Strategy map to `strategy_map_page`). Every link here is
a link, never a page mention or a database block, so the section reads as text. Where the connector
cannot make a table, write each row as one paragraph in the same order, "**Component**: purpose.
Examples: examples. Planning cadence and triggers. Skill."; nothing is dropped.

| Component | Purpose | Examples | Planning cadence and triggers | Skill |
|---|---|---|---|---|
| Team | Who is on the team. Every Objective belongs to one team, and owners are drawn from its members | "Growth: Sam (lead), Priya, Alex" | At setup; when someone joins or leaves | `/setup-growth-system` |
| Objective | Where the team must get to this quarter. It's the Objective in an OKR: qualitative, ambitious and easy to remember, with no number in it. Set 2 to 3 per team, and 3 to 5 for the whole company | "Make repeat purchase our engine of growth"; "Improve Meta Ads acquisition efficiency" | Quarterly, at the quarter's start | `/to-objectives` |
| Strategy map | Each quarter's growth model, its weakest steps and links to its Objectives | "2027 Q1: repeat purchase is the weakest step, with only 18% of first-time buyers ordering again within 90 days" | Quarterly, with the Objectives | `/to-objectives` |
| Initiative | A workstream that moves one Objective. It carries one Key result, the KR in an OKR: a measurable outcome with a baseline and a target. Set 3 to 5 per Objective | "Lift 90-day repeat rate from 18% to 24% with a post-purchase programme"; "Build an ad production system for Meta Ads, from 10 new ads a month to 30" | Quarterly, after the Objectives | `/to-initiatives` |
| Project | The whole context of one piece of work | "Launch a replenishment email flow timed to the 60-day reorder window" | When an Initiative's next piece of work starts | `/to-projects` |
| Task | The action a person or Claude does; an Experiment is a Task that tests a hypothesis | "Write the flow's three emails"; Experiment: "Test free shipping against 10% off on the second order" | When a Project is prioritised; the board triaged with `/prioritise` | `/to-tasks` |
| Issue | An open problem nobody has the answer to yet | "Subscribers cancel after their second delivery and we don't know why" | As one comes up | Coming soon |
| Decision | A choice the team complies with; a new one supersedes an old one, never edits it | "No discount over 15% outside Black Friday" | When one is settled: the outcome of a meeting, of an email or Slack thread, an Issue closed, a test result acted on, a project close-out | Coming soon |
| Learning | What the team concluded, rated on the evidence ladder | "Free shipping lifts second orders more than 10% off (two tests)" | After a test result, customer survey, aggregated review findings or a piece of analysis | Coming soon |
| Insight | What customers say, in their own words | "I always run out before I remember to reorder" | When customer evidence comes in: surveys, aggregated reviews, interviews, support tickets | Coming soon |

**## The four principles**

A two-by-two grid: two columns of equal width, each holding two callouts, one per principle.
Left column: Maximise learning (icon 🔬, green background), then Balance art and science (icon
🎨, purple background). Right column: Seek impact (icon 📈, orange background), then Stay agile (icon
⚡, yellow background). Each callout holds the principle's name in bold on its first line and, under
it, one line condensed from its text in `principles.md`. Under the grid, outside it, one paragraph:
"From Brian Balfour. [How Crux reads them](https://gocrux.io/growth-system)."

A divider.

**## The databases**

Three columns of equal width, so they read as one row of three. Each column opens with its label
as a third-level heading on a coloured background, the column's header bar: Plan on blue, Do on
orange, Learn on green. Under it, its entries in the order given, each followed by its grey line,
as written here. Every entry carries its grey line, the Strategy map's included; a repair writes a
missing or drifted one in the Plan column back to this wording.

- **Plan:** Teams ("Who is on each team; every Objective belongs to one."), Objectives ("A quarter's direction, served by 3 to 5 Initiatives."), Strategy map ("Each quarter's growth model and weakest steps."), Initiatives ("Workstreams, each with one Key result."), Projects ("The whole context of each piece of work.").
- **Do:** Tasks ("The board: tasks and experiments."), Issues ("Open problems nobody has the answer to yet.").
- **Learn:** Decisions ("Choices the team complies with."), Learnings ("What we concluded, rated on evidence."), Insights ("What customers say, verbatim.").

Under the columns, outside them: the Settings page, then one grey line, "Kept by setup; do not edit."

The databases, the Strategy map and the Settings page are children of this page, so Notion already
shows each as a block on it. Each entry is that block itself, moved into its column and still carrying its icon, so every
child appears once and the page holds no loose list of them. A rewrite of the page must name every
child block it keeps, because a child left out is deleted; never drop one. Where the connector
cannot move a child block into a column, the entry is a link to it instead and the child blocks
stay where Notion put them, so each shows twice: better than a child lost.


## The Strategy map page

Titled `Strategy map`, with its icon from `notion-schema.md`, a child of the Growth system page. Body: empty. It holds no section until `/to-objectives` writes the first, one `## <quarter>` per quarter as "Pages" in `notion-schema.md` fixes it. A Strategy map that an earlier version of this skill created may hold `## Objectives` and `## Reasoning`: a repair removes each that holds nothing under it, and leaves one that holds content as it is, named in the close. Every `## <quarter>` section stays as it is.
