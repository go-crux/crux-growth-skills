# Objectives layout

What step 8 writes, with its headings fixed so two quarters, and two brands, read the same and an empty heading stays visible. Terms are in `growth-system-glossary.md` and `glossary.md`. Properties are those of Objectives in `notion-schema.md`.

## An Objectives row

| Property | Written as |
|---|---|
| `Objective` | the direction in a short phrase, such as "Improve order value" |
| `Quarter` | the quarter, as `2027 Q1`, reusing an existing option; a carried row keeps its earlier quarters and gains this one |
| `Status` | Active |
| `Team` | the chosen Team's row on Teams, exactly one; `Owned by` is never written, because the Team owns the Objective |
| `Why` | one or two sentences: the Weakest step it answers and what the evidence says |

`Why` of a row closed as Dropped, or replaced, keeps its text and gains one line at the end: `Dropped <quarter>: <reason>`.

## An Objective's page body

Four second-level headings, in this order, written as explicit `heading_2` blocks with paragraph and bulleted-list blocks beneath. Each cites rows by `ID` and title.

1. `## Weak steps`: each Weakest step it answers, with its rate, its Comparison and whether either is estimated.
2. `## Learnings`: each `LRN-n` cited, with its `Evidence strength` and one line on what it means for this Objective.
3. `## Insights`: each `INS-n` cited, with one line on what customers say.
4. `## Issues`: each `ISS-n` cited, with one line on why it bears on this Objective.

A heading with nothing under it reads `None cited.` In a cold start, context the user supplied, with no row behind it, goes under `## Weak steps` as "Supplied by the team: <one line>", unless it is plainly a learning, an insight or an issue, in which case it goes under `## Learnings`, `## Insights` or `## Issues`. A heading where nothing is cited keeps `None cited.`

## The Strategy map section

One section per quarter, at the top of the Strategy map page, above the newest existing section; every older section stays as it is. The section holds one Growth model and its Weakest steps for the business, then each Team's Objectives under the Team's name. The first Team's run writes the whole section. A later Team's run for the same quarter adds its `###` block to the end of the existing section and writes no second section.

1. `## 2027 Q1`, an explicit `heading_2` block.
2. One paragraph naming the source: "From the Growth Brain: the last 90 days to <date> against the 90 before." or "Stated by the team, <date>." and, for the ecommerce default, the repeat ratio's line: "The repeat ratio is returning customer orders per first order in the same window."
3. The Growth model table, as a table block:

   | Step | Rate | Now | Comparison | Weakest |
   |---|---|---|---|---|

   One row per step of the chain, then one row for order value where the model has one. `Now` and `Comparison` carry the figures as the Comparison glossary entry sets them, with `estimated` after any estimated figure and "No data" where none exists. `Weakest` reads "Weakest" on each Weakest step and is empty on the rest.
4. One paragraph: `Weakest steps:` and each by name with its one-line reason.
5. One explicit `heading_3` block per Team, `### Growth` for a Team named Growth, then a bulleted list under it: one bullet per Active Objective of that Team on the quarter, carried, kept and re-worded ones included, as a mention of its row, with a nested bullet `Candidate Initiative: <title>, <one line on the step and the Key result it might own>` for each Candidate Initiative that would serve it. A quarter with no Candidate Initiative has no nested bullets.

A later Team's run leaves the Growth model table and Weakest steps as the first run wrote them. Where its own run found rates that differ, step 7 says so and offers to replace the table, the source paragraph above it and Weakest steps; they change only on the user's confirmation. A re-run for a Team whose `###` block already exists replaces that block's bullets only, on the user's confirmation in step 7, and leaves every other block as it is. Under each Objective that stays on the quarter, the nested bullets already there are kept word for word, with whatever ends them (`→ INI-3`, `→ Project under INI-3` or `Not taken: <reason>`), because `/to-initiatives` writes those marks and reads them to know what is settled. New Candidate Initiatives go under them.
