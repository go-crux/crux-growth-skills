# Initiatives layout

What step 6 writes on an Initiatives row, so two quarters and two brands read the same. The page body is fixed by `initiative-contract.md`. Terms are in `growth-system-glossary.md` and `glossary.md`. Properties are those of Initiatives in `notion-schema.md`.

## An Initiatives row

| Property | Written as |
|---|---|
| `Initiative` | the Key result, with its number in it, such as "Lift the second-order rate to 22%" or "Sign 4 new retainers"; never a bare workstream phrase. A re-run matches the row by its `INI-n`, so a changed number is a Changed field, not a new row; a title is never reworded without the user's yes |
| `Objective` | the relation to the one Objective it serves |
| `Key result` | the baseline and how the result is read, not a restatement of the title: "baseline 18% this quarter; share of first-time buyers ordering again within 90 days" |
| `Target` | the number the Key result aims at, as a number: `22` |
| `Target unit` | what `Target` counts: `%`, `orders a month`, `£ per order` |
| `Target date` | the day the Key result is read. Recommend the last day of the quarter (31 March, 30 June, 30 September, 31 December); a Carried Initiative keeps its date until the user moves it |
| `Quarter` | the quarter, as `2027 Q1`, reusing an existing option; a Carried row keeps its earlier quarters and gains this one |
| `Why` | one or two sentences: the Weakest step it answers, the evidence, what it unlocks. Never a restatement of the Key result; a reason nothing grounds is a Named gap |
| `Owned by` | exactly one person who is a member of the Notion workspace, proposed from the `Members` of its Objective's Team; a name that matches nobody is reported and left blank |
| `Status` | On track on a new row. An existing row's `Status` is the team's live state: this skill never proposes a change to it, except Done for a closed row |

`Why` of a row closed as a Dropped Initiative keeps its text and gains one line at the end: `Dropped <quarter>: <reason>`.

## What a Changed row compares

The fields a proposal can change on a row: `Initiative`, `Objective`, `Key result`, `Target`, `Target unit`, `Target date`, `Quarter`, `Why`, `Owned by`. A blank field the proposal fills is written on the yes. A field the row already carries and the proposal states differently waits, shown as what it says now and what it would say.

## The page body

The six sections of `initiative-contract.md`, in its order, drafted from:

- **Overview**: the row, dated with the run's date.
- **Outcome**: the Key result and the Objective's `Why`, made countable. For a Lagging Key result it names the event counted (a signing, a go-live), not the cash that lands after the quarter.
- **Plan**: the Candidate Initiatives pushed down under it by the Level test and the Weakest-step work the Strategy map names, as Plan rows reading `Not filed`. A Candidate Initiative marked `Not taken` is no Plan row. A Lagging Key result's Plan ends with the line `Fed by: INI-4, INI-7 (main: INI-4)` and its one sentence on the sequence, using the `INI-n` the grill agreed; an Initiative with no feeder has no such line, and a `Fed by` line left on one is shown in step 5 for removal and deleted with its sentence on the user's yes.
- **Constraints**: the Active Decisions and Learnings from the context load that bind every Project here.
- **Open questions**: each Named gap the grill left open, with an owner.
- **Sources**: the Objective, the Strategy map section, the cited Learnings, Insights and Issues, and any plan document the user handed over.

## The Candidate marks

Written last in step 6, on the quarter's `## <quarter>` section of the Strategy map (`strategy_map_page`). Each Candidate Initiative is a nested bullet, `Candidate Initiative: <title>, <one line>`. A Candidate mark goes at the end of that bullet's text after one space, one mark per bullet:

| What became of it | Candidate mark |
|---|---|
| it is an Initiative, new or already on the quarter | `→ INI-3` |
| the Level test pushed it down to a Project under an Initiative | `→ Project under INI-3` |
| the user declined it | `Not taken: no capacity before the peak` |

- `INI-3` is the row's own `INI-n`, and a New row's is read from the row after it is created.
- The reason after `Not taken:` is the user's, in their words and shortened to one clause. Where they gave none, ask.
- A bullet that already ends in a Candidate mark keeps it. A Candidate Initiative the user has not settled gets none, and stays open.
- Nothing else on the page changes: not the Growth model table, the Weakest steps paragraph, the Objective bullets, another quarter's section or a Candidate Initiative's wording.
