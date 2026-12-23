---
name: to-objectives
description: Agree a team's Objectives for the quarter in the growth system. Use when the user asks to set, plan or agree the quarter's Objectives or growth direction, or to decide what a team should focus on next quarter. Use when the user asks to carry, close or drop last quarter's Objectives. Not for breaking an Objective into Initiatives, which is /to-initiatives. Needs the growth system in Notion; a Growth Brain is optional.
---

# Agree the quarter's Objectives

Leave one Team with its Objectives for the quarter (the Objective count), each a row on Objectives linked
to that Team and grounded in the Growth model's Weakest steps and in the Learnings, Insights and Issues,
and the Team's place in the quarter's section on the Strategy map page. The Team's last quarter's
Objectives are carried, closed or dropped first, and each Objective already on the quarter is kept, replaced or re-worded. The user sees
only the chat and their Notion, never this skill or its references: say what was found and what will
be written in plain words, and never name a file, a key or a tool.

This skill runs the `to-objectives` row of the Who runs what table in `references/context-load.md`:
all five reads, with read 5 replaced by the Active Objectives and their Initiatives. It runs
without a Growth Brain (ADR-0001). The terms Objective, Growth model, Strategy map, Key result,
Initiative, Team, Carry, Context load and Settings page are those of `references/growth-system-glossary.md`;
the quarter, Objective count, Last quarter's Objectives, Quarter's existing Objectives, Cold start, Rate, Comparison, Estimated, Weakest step,
Altitude test, Candidate Initiative, Round, Frontier and Brain line are those of
`references/glossary.md`. Use them as written. `references/notion-schema.md` is the one home of every
property and of "Finding the system"; `references/objectives-layout.md` fixes what step 8 writes;
`references/growth-model.md` is step 5's method. Every Notion action here is a capability (search,
fetch a page, query with a filter, create a page, update a page, insert page content): use whichever
tool in the session does it, and read every database by a filter, never through a saved view.

## 1. Find the system

Serves the principle Stay agile: every run starts from the system as it is now.

Check that the session can search Notion. Without it, stop and say, in plain words, that this runs on
the team's own Notion: add the Notion connector in the app's connector settings, give it access to the
workspace, then ask again. Then run "Finding the system" in `references/notion-schema.md`. Stop with
its message where it stops: no system, or a `schema_version` below 3, or a setup in progress, each
sending the user to `/setup-growth-system`. Make no other Notion call before it has passed.

**Done when** the lookup has returned the Settings page's values, or the skill has stopped with its
message and made no other Notion call.

## 2. Load the context

Serves the principles Balance art and science and Maximise learning: the user can judge the context
behind the draft, and the draft starts from what the team already learned.

Run the context load in `references/context-load.md`, all five reads, with read 5 replaced as the
`to-objectives` row says: query Objectives with `Status` Active, each with its `Team`, then each one's
Initiatives by its `Initiatives` relation (pass 1: title, `ID`, `Status`; pass 2 opens each Initiative's
`Key result` and `Target`, for the chosen Team's Objectives once the Team is settled). Also query
Teams: each row's `Team`, `Members` and `Lead`. Every lever and channel is in play before the Weakest
steps are known, so pass 2 of reads 2 to 4 opens the rows that are on any lever; when step 5 names the
Weakest steps, open any further row on them. Name what each read showed, empty reads included, as
obligation 1 says.

Settle the quarter and the Team in the same message, which is the first Round:

- **The quarter.** Take it from the user's request; with none named, propose the one the glossary
  gives and word the question so "yes" accepts it. Write it as `2027 Q1`.
- **The Team.** With one row on Teams, use it without asking and say so ("Setting Objectives for
  Growth, the only Team."). With several, ask which Team this run is for, recommending the one the user
  is a Member of where the session shows who the user is, and naming each Team's `Lead`. Where the
  user is a Member of none, or of several, ask plainly and recommend none. A user who names a Team in
  the request has answered. The Objective count follows from the Team: 3 to 5 for the Team called
  Company, 2 to 3 for any other.

Wait for the answer. From here every count, carry and close concerns the chosen Team's Objectives only;
Objectives on other Teams are named in the read and left as they are.

**Done when** the message names all five reads and the Teams read with their counts and what was
opened, and the quarter and the Team are stated (agreed, where they were proposed), with the Objective
count that follows.

## 3. Close last quarter first

Serves the principle Stay agile: a quarter's plan changes in the open, on one row with its history.

This step has two branches, and runs each one that applies: the Team's Last quarter's Objectives, and the
Team's Quarter's existing Objectives. Skip it only when neither applies, and say so.

**Last quarter's Objectives.** Where an Active Objective on the Team lacks the quarter in `Quarter`, show
each with its `Quarter`, its `Why` and its Initiatives' `Status`, `Key result` and `Target`, and propose,
one recommendation each, worded so "yes" accepts it:

- **Carry**: add the quarter to `Quarter`, keeping its earlier quarters. Recommend it where its
  Initiatives are still on track or its Weakest step is still weak.
- **Done**: set `Status` to Done. Recommend it where its Initiatives are done and its step recovered.
- **Dropped**: set `Status` to Dropped and add the line the layout gives to `Why`. Ask for the reason
  where the user has not given one.

**Already on the quarter.** Where an Active Objective on the Team already holds the quarter in `Quarter`,
show each with its `Why` and its Initiatives' `Status`, `Key result` and `Target`, and propose, one
recommendation each, worded so "yes" accepts it:

- **Keep**: leave the row as it is; it counts toward the Objective count. Recommend it.
- **Replace**: set `Status` to Dropped and add the line the layout gives to `Why`. Ask for the reason
  where the user has not given one. It does not count, so step 6 drafts its successor.
- **Re-word**: the row keeps its `OBJ-n` and counts toward the Objective count. Ask for the new
  wording of its `Objective`, and of its `Why` where that changes.

Wait for the user's answer. Carried, kept and re-worded Objectives count toward the Objective count,
within the Team and no further: where they already reach its upper limit, no new Objective is drafted,
and where they pass it, ask which to close. Initiatives under a closed Objective are left as they
are; `/to-initiatives` reviews them. Nothing is written yet: the answers are held for step 8.

**Done when** each of Last quarter's Objectives carries the user's Carry, Done or Dropped, each of the
Quarter's existing Objectives carries the user's Keep, Replace or Re-word, and the number of Objectives
still to draft (the Objective count's upper limit, and at least its lower limit, minus those carried,
kept or re-worded) is stated; or the step was skipped because neither branch applied.

## 4. Cold start

Serves the principle Maximise learning: a first plan starts from everything the team already knows.

Skip this step unless Learnings, Insights and Last quarter's Objectives all came back empty in step 2.
Then ask once, in one message, for any context there is: reviews, survey results, customer research,
last plan, known problems, with a page link or a pasted text for each. Say that "nothing" is a fine
answer. Digest what comes back into notes that cite their source, and wait for no second ask: where
it is "nothing", the run goes on and the Objectives rest on the Growth model alone, which step 7
says.

**Done when** the user has been asked once and answered, and what they supplied is digested into
sourced notes, or the step was skipped.

## 5. Build the Growth model

Serves the principle Seek impact: the Weakest steps are where effort pays most.

Follow `references/growth-model.md`: the ecommerce default (sessions, first orders, returning customer
orders, with order value beside it) with its rates computed from the Growth Brain for
the last 90 days against the 90 before where the session has one, otherwise the team's own steps and
rates with any missing rate marked Estimated and the Brain line said once. Show the Growth model as a
table (step, rate, now, Comparison) and name the Weakest steps, at most three, each with its reason.
Ask the user to confirm the chain and the Weakest steps, with a recommendation worded so "yes"
accepts it.

**Done when** every step of the chain shows a rate, a Comparison or the words "No data" or
"estimated", the Weakest steps are named and the user has confirmed or changed them.

## 6. Draft

Serves the principle Seek impact: the few directions worth a quarter, chosen on evidence.

Draft the Objectives still to be drafted (step 3's number), at least the Objective count's lower limit
where none are carried, kept or re-worded. Each has the phrase for its `Objective`, the Weakest step it answers, the
`Why`, and the evidence it rests on: each `LRN-n`, `INS-n` and `ISS-n` cited by `ID` and title, or the team-supplied
context from step 4. Where the evidence for a draft is thin, say so on it and do not invent a citation.

Apply the Altitude test to each draft. A direction such as "focus on retention" or "improve order
value" passes where 3 to 5 Initiatives on different steps could serve it. A draft one metric would
settle fails: propose it as a Candidate Initiative under the Objective it would serve instead.

**Done when** every draft passes the Altitude test, names its Weakest step and cites its evidence, and
the Team's carried, kept, re-worded and drafted Objectives together fall within the Objective count.

## 7. Grill

Serves the principle Stay agile: a Decision is flagged, never worked around.

Grill the draft in Rounds. Each Round is numbered questions, each with a recommendation worded so
"yes" accepts it ("just write it" accepts every remaining one), then the skill waits. Cover, in order
of what is open: the direction and wording of each Objective, whether the number of Objectives is
right for the Team's capacity within its Objective count, the Weakest step each answers, and each Candidate
Initiative. Run the second obligation of `references/context-load.md` against every Active Decision
and put any breach to the user in its Round before going on. Fold the answers into the draft and
repeat until the Frontier is empty.

Close with a summary: the quarter and the Team; each Objective with `Why`, evidence and Candidate
Initiatives; each carried, closed, dropped, kept, replaced or re-worded row with its change; the Growth model table; and, for a
Cold start with nothing supplied, that the Objectives rest on the Growth model alone. Where the Strategy
map already holds a section for the quarter, add what the writes would do to it: the Team's heading
added, or its block replaced, and the section's Growth model and Weakest steps left as they are unless
this run's rates differ, in which case offer to replace them, with the paragraph naming their source. Say that nothing
is written until the user confirms, and write nothing until they do.

**Done when** the Frontier is empty, every Active Decision has been checked, and the user has
confirmed the summary in words ("yes", "write it").

## 8. Write

Serves the principle Maximise learning: the evidence goes on the row, so every later context load reads it.

Write on the confirmation, in this order, laid out as `references/objectives-layout.md` fixes:

1. **The updates agreed in step 3**: for each carried Objective add the quarter to `Quarter`; for each
   Done, Dropped or Replaced one set `Status` (and the `Why` line for Dropped and Replaced); for each
   re-worded one write the new `Objective`, and the new `Why` where one was agreed, on the same row, which
   keeps its `OBJ-n`. A kept row is left as it is.
2. **New Objectives rows**: `Quarter`, `Status` Active, `Team` (the chosen Team's row), `Why`, then the
   body as explicit `heading_2` blocks, because a markdown write drops headings. Write no `Owned by`: the
   Team owns the Objective.
3. **The Strategy map section**: where the page has no section for the quarter, insert the quarter's
   `## <quarter>` section at the top of the page, above the newest existing section and touching no
   older block. Where another Team's run already wrote the quarter's section, add this Team's
   `### <Team>` heading and its Objectives to that section, leaving its growth model and Weakest steps
   as they are, and never write a second section for the quarter. Where this Team's heading is already
   there, replace its bullets only, keeping the Candidate Initiative bullets the layout keeps. Replace the
   Growth model table, its source paragraph and Weakest steps only where the user confirmed that in step 7. Where the session cannot insert at a
   position, add the blocks at the foot and say so in step 9. The page ID is `strategy_map_page`.

Read every row and the Strategy map page back. Check each property against the confirmed summary, each
body for its four headings in order, and the Strategy map for the quarter's one section, with this
Team's heading and links and every block the summary did not change as it was. Where a write failed or a read-back
differs, say which and correct it, then read back again.

**Done when** every row reads back with its `OBJ-n`, `Quarter`, `Status`, `Team` and `Why`
as confirmed, this run wrote no `Owned by`, every new body shows its four headings verbatim, and the Strategy map
shows one section for the quarter, holding this Team's heading with its Objectives, every block the
confirmed summary did not change as it was.

## 9. Report

Tell the user, in the chat: each Objective with its `OBJ-n`, its Team and its link; each carried, done,
dropped, kept, replaced or re-worded row; the Strategy map section's link; the Weakest steps; any Candidate Initiatives; any
Strategy map blocks placed at the foot; and the Initiatives left under closed Objectives.
Then point at `/to-initiatives` as the next step, which breaks each Objective into 3 to 5 Initiatives.

**Done when** the message carries every item above that applies and names `/to-initiatives`.
