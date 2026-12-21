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

This section is setup's own: a repair rewrites it to this layout wherever it differs (step 3 of
`SKILL.md`), so write it exactly as here.

One callout, icon 🪜, blue background, holding the hierarchy line in bold: "**Objective → Initiative → Project → Task**". Each of the four names is a plain text link to its database, by the IDs in the Settings page block: Objective to the Objectives database (`objectives_database`), never the Strategy map.

Under the callout, a table with its header row on, its rows in this order and its text verbatim.
Each Component cell is the component's name in bold, as a plain text link to its database or page
by the IDs in the Settings page block (the Strategy map to `strategy_map_page`). Every link here is
a link, never a page mention or a database block, so the section reads as text. Where the connector
cannot make a table, write each row as one paragraph in the same order, "**Component**: purpose.
Planning cadence and triggers. Skill."; nothing is dropped.

| Component | Purpose | Planning cadence and triggers | Skill |
|---|---|---|---|
| Objective | A quarter's qualitative direction, served by 3 to 5 Initiatives | Quarterly, at the quarter's start | `/to-objectives` |
| Strategy map | Each quarter's growth model, its weakest steps and links to its Objectives | Quarterly, with the Objectives | `/to-objectives` |
| Initiative | A workstream serving one Objective, with one Key result | Quarterly, after the Objectives | `/to-initiatives` |
| Project | The whole context of one piece of work | When an Initiative's next piece of work starts | `/to-projects` |
| Task | The action a person or Claude does; an Experiment is a Task that tests a hypothesis | When a Project is prioritised; the board triaged with `/prioritise` | `/to-tasks` |
| Issue | An open problem nobody has the answer to yet | As one comes up | Coming soon |
| Decision | A choice the team complies with; a new one supersedes an old one, never edits it | When one is settled: the outcome of a meeting, of an email or Slack thread, an Issue closed, a test result acted on, a project close-out | Coming soon |
| Learning | What the team concluded, rated on the evidence ladder | After a test result, customer survey, aggregated review findings or a piece of analysis | Coming soon |
| Insight | What customers say, in their own words | When customer evidence comes in: surveys, aggregated reviews, interviews, support tickets | Coming soon |

When the capture skills ship, each "Coming soon" becomes that skill's name, here and in the repair.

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

- **Plan:** Objectives ("A quarter's direction, served by 3 to 5 Initiatives."), Strategy map ("Each quarter's growth model and weakest steps."), Initiatives ("Workstreams, each with one Key result."), Projects ("The whole context of each piece of work.").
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
