---
name: setup-growth-system
description: Set up, repair or finish the growth system in the user's own Notion. Use when the user asks to set up, create or start a growth system, or to get a Notion workspace for planning and tracking growth work. Use when the user asks to repair, update or finish an existing growth system, such as after a deleted property or an interrupted setup. Needs a Notion connector; no Growth Brain needed.
---

# Set up the growth system

Leave the user with a complete growth system in their own Notion: a Growth system page in a teamspace, holding
nine databases, their views, a Strategy map page and a Settings page, and one Team, Growth, with no
other rows. Where a system already exists, add only what it is missing; a system at Schema version 1
or 2 is brought to 3 with every value it held kept. The user answers one confirmation and no
questions, except which system or database to use when there are two, and which team when an Objective has none, Teams holds several and none is Growth. The skill writes only to the user's Notion
and never uses a Growth Brain (ADR-0001). The user sees only the chat and their Notion, never this
skill or its references: say what is being created in plain words, and never name a file,
a key or a tool.

The terms Growth system, Growth system page, Settings page, Schema version, Strategy map and the
rest are those of `references/growth-system-glossary.md`; Change list, Difference and Prefix fallback
are those of `references/glossary.md`. Use them as written. `references/notion-schema.md` is the one
home of the schema (every property, option, formula, relation and view), the Settings page block and
"Finding the system"; this skill states none of it again. Every Notion action here is a capability
(search, list teamspaces, look up the signed-in user, find a person by name, fetch a page or
database, create a page, create a database, add a property, create a view, set an icon, create a row,
update a page, move a page or block, restore from the trash);
use whichever tool in the session does it.

**One path for every run.** A build is a repair against an empty system. Step 3 compares the live
system with the schema and lists what is missing; step 4 asks for one yes and step 5 adds it. The same steps run whether
the list is everything, a single property or nothing.

**Additive only.** The run adds databases, properties, select options, views and pages. It never
renames, removes or retypes any of them, and never deletes a row. It creates no row but the Team
Growth, and edits no row but to set a blank `Team` on an Objective (step 5, item 8). It never writes
a page body the user may have edited, apart from the parts setup owns: the Growth system page's
"How it fits together" section, the grey lines in its Plan column, and the empty headings an
earlier version left on the Strategy map (ADR-0024). A removed select option blanks every row that held it, so
options are never removed or renamed. The one exception is the Schema version 1 to 2 move (step 5,
item 7, and "Additive only" in `references/notion-schema.md`): it creates Objectives rows, turns
Initiatives `Quarter` into a multi-select, relates each Initiative to its Objectives row and, only
once every Initiative that held a value is related, deletes the `Objective` select. Every value that
select held is on a row first.

## 1. Check the connector

Check that the session can search Notion and create pages, databases and views. Then list the
teamspaces the user belongs to, for step 4 to choose from as "Pages" in
`references/notion-schema.md` says. Where it cannot list teamspaces, carry on with none.

Where any of those four is missing, stop and create nothing. Tell the user in plain words that the
growth system runs on their own Notion, and how to add it: in their app's connector settings, add the Notion connector,
sign in, give it access to the workspace, then ask again. Name no tool.

**Done when** the session can search and create pages, databases and views, and its teamspaces are
listed (or there are none), or the skill has stopped with that message and made no Notion call that
writes.

## 2. Find the system

Search Notion for the exact title `Growth system settings`, the first move of "Finding the system"
in `references/notion-schema.md`. Count only pages with that exact title.

- **None:** there is no system. Go to step 3 with every item missing.
- **More than one:** list them (title, parent page, last edited) and ask which is the team's;
  accept a pasted link instead. Use that one for the rest of the run and leave the others alone.
- **One:** use it.

Read the chosen Settings page's block. Fetch the Growth system page it names (`growth_system_page`,
or the Settings page's parent where the block lacks the line). When that page no longer exists, stop
and say so: the system lived under it, so ask the user to restore it from Notion's trash and run
setup again. Create nothing.

When `schema_version` is higher than the schema's, stop: a newer plugin built this system, so tell
the user to update the plugin and run setup again.

**Done when** the search has run and the skill has either chosen one Settings page and read its
block, or found none, or stopped with one of the messages above.

## 3. Compare

Serves the principle Stay agile: a system the schema has outgrown is brought up to date in one
step, never rebuilt.

Compare the live system with `references/notion-schema.md` and write down the **Change list**
items, grouped by where they belong. With no Settings page everything is missing, and the Settings
page and the Growth system page are the first two items. Otherwise check each of these against the
live Notion by fetching it:

1. **Databases.** For each of the nine, take `<name>_database` and `<name>_data_source` from the
   block and fetch the database.
   - **Line absent:** a run may have stopped after creating the database and before recording it.
     Look among the Growth system page's own children for a database with the exact title, and
     adopt it: record its IDs, then compare it like any other. Found more than one: ask which.
     Found none: the database is missing.
   - **Line present, database gone** (not found, or in the trash): the database is missing. Its
     rows are not recoverable by the skill. Say so, and that restoring it from Notion's trash
     first keeps them.
2. **Properties and options.** For each database that exists, match every property of its table by
   exact name. Absent: missing. Present with the schema's type: for a select or status, match every
   option by name and list each absent one as missing (extra options and other groupings stay).
   Present with another type: a **Difference**, except Initiatives `Objective` and `Quarter` on a
   system that item 7 finds at Schema version 1, which are the move. A relation counts as present
   when it relates to the database the Relations table names. A property the schema does not list,
   such as the `Owned by` a version 2 Objectives database holds, is left as it is and never read.
3. **Views.** Match each row of the Views table by database and view name. Absent: missing. A view
   present under that name stays as the user has it, whatever its filter.
4. **Pages.** The Strategy map: `strategy_map_page` from the block, fetched; where the line is
   absent, a child of the Growth system page titled `Strategy map`. Absent: missing. The Growth
   system page body: missing only when the page holds nothing but its child pages and databases,
   as after an interrupted run; a page with any other content stays as the user has it, apart from
   the parts item 5 compares. Where the
   Growth system page is private and step 1 listed a teamspace, note it for
   step 7; it is not a Change list item, and a repair never moves the page.
5. **The parts of the pages setup owns**, at any Schema version: on the Growth system page where
   item 4 did not find its body missing, and on the Strategy map where it is present. Compare each
   with `references/page-layout.md`; each difference is a **page text item**:
   - **How it fits together.** Where the page holds that heading, compare the section under it
     with the layout: the callout's chain and its five links (Team to the Teams database,
     Objective to the Objectives database), and the table, row by row and cell by cell. Any difference makes one Change list
     item: rewrite How it fits together to the current layout. Where the user has removed the
     heading, the page stays as it is: nothing is written back.
   - **Plan grey lines.** Each Plan entry, the Strategy map included, followed by its grey line as
     the layout writes it. Each missing or drifted line is a Change list item.
   - **The Strategy map's old headings.** Where it holds `## Objectives` or `## Reasoning`, see
     whether anything sits under it before the next heading. Empty: a Change list item to remove
     it. Holding content: note it for step 7; it stays.
6. **The Settings page block.** Missing lines are those the items above will add. When
   `setup_state` is `in_progress`, an earlier run did not finish.
7. **The version 1 to 2 move.** Read Initiatives `Objective` and say which of three states it is in:
   - **A select:** the move is needed in full. Query the Initiatives data source and note each value
     of the `Objective` select in use, how many Initiatives carry it, and the union of those
     Initiatives' `Quarter` values; note whether `Quarter` is still a select. Initiatives with no
     `Objective` value are left unrelated. Note any Objectives row already titled with a value (an
     earlier run made it) and any Initiative already related to it: those are skipped.
   - **Absent, with a relation named `Objective (new)` to Objectives:** an earlier run stopped after
     deleting the select; only the naming remains.
   - **A relation to Objectives:** nothing to do.
8. **The Growth row and each Objective's Team.** Read Teams where it exists. Name the Team the run
   will use: its only row where it holds one; where it holds several, the one titled `Growth`, and
   where none is, ask which, but only when an Objective needs a Team (below); where Teams is missing
   or holds no row, the Growth row, to be created.
   Query Objectives for each with no `Team`, by title: where Teams or Objectives `Team` is missing
   that is every Objective, and the rows item 7 will create join them. Name the person signed in to
   Notion, for `Lead`; where the connector cannot say who that is, `Lead` and `Members` stay blank
   and step 7 says so.

**Done when** every database, every property and select option, every view and both pages of the
schema is on the Change list as either present, missing, or a Difference, each missing
database, property, option, view and page is named with the database it belongs to, How it fits
together, each Plan grey line and each old Strategy map heading is on the list as matching, to
write or to remove (or noted as holding content), and the version 1 to 2 move is on the list as
needed in full, naming each value with its Initiative count and Quarter union, as only the naming
left, or as nothing to do; and the Growth row is on the list as to create or present, with the Team
named (or not needed, where every Objective has one) and each Objective that has no Team listed by title.

## 4. Confirm

**The Change list.** Send one message, in plain words, and ask for one yes:

- **Against no system (a build):** everything the run will create: the Growth system page and where
  it will live, as "Pages" in `references/notion-schema.md` chooses the teamspace (name it, and
  where there is a choice, list the others and say the yes can name one instead: "yes, in
  Marketing"); the Settings page; the nine databases
  by name with one line on what each is for (the Growth system glossary's definitions); their
  views; the Strategy map page; the explainer, the principles and the databases laid out on the
  Growth system page; and one row, a team, Growth, with you as lead, named in those words so the
  yes can rename it or add members ("yes, call it Acquisition", "yes, with Priya and Sam as
  members"). State that this is the only row created and that nothing existing is touched.
- **Against an existing system (a repair):** exactly the missing items, each with the database it
  goes in, and any **Differences**, each with what the schema expects and the line that it is left
  as it is. Where an earlier setup was interrupted, say that this run finishes it. State that
  nothing is renamed, removed or changed and that no row is touched, apart from the Team items
  below, the Schema version 1 move below and the page text items, where they apply. Name any database the
  Settings page records that Notion no longer holds as one to recreate empty, so the one yes covers it.
  - **Page text** gets one line each: rewrite How it fits together to the current layout; write
    back each missing or drifted Plan grey line (name the entry); remove each empty old heading
    from the Strategy map (name it). Say that nothing else on either page is touched.
  - **Teams, where step 3 found any of it missing** gets one item in plain words: a Teams database
    (who is on each team, which every Objective belongs to) holding one row, a team, Growth, with you
    as lead, so the yes can rename it or add members; a `Team` property on Objectives; and each
    Objective with no Team set to that team, every one named by title. Where the team is one that
    already exists, name it instead of Growth. Say that Objectives' old `Owned by` column, where
    there is one, stays with its values and is no longer read.
  - **A system at Schema version 1** also gets this item, in plain words: Objectives becomes its own
    database, and each value of the `Objective` select in use becomes a row on it (name each value
    and how many Initiatives carry it); every Initiative with a value is related to its row;
    Initiatives `Quarter` becomes a multi-select with its values kept. Say that the old `Objective`
    select is deleted, the one thing the run removes, and only after the run has read back that every
    Initiative that had a value is related. Say that no value is lost. Where an earlier run already deleted the select, say only that the
    relation is named `Objective`.

When the Change list is empty, `setup_state` is `complete` and `schema_version` is the schema's,
say that the system is complete and report any Differences. Change nothing and stop.
When it is empty but one of those two needs finishing, say so and go straight to step 6.

On anything but yes, change nothing and stop.

**Done when** the user has answered the one yes, or the skill has stopped without a write.

## 5. Add

Serves the principle Maximise learning: every later Learning, Decision and Insight lands in one
place the whole team's skills read.

**On the yes, add every missing item in this order, with no further question.** Each item is done
when it exists with everything `references/notion-schema.md` gives it. Items an earlier step
found present are skipped.

1. **The Settings page.**
   - **Against no system:** create the Growth system page, titled `Growth system`, at the top level
     of the teamspace the yes settled, exactly as "Pages" in
     `references/notion-schema.md` places it. Keep its ID, and fetch it: where it landed anywhere
     else, move it there. Where it cannot be placed there, say so now, carry
     on, and name where it is in step 7. Then
     create the Settings page at once, as a child of it: the opening line and the fenced block as
     "The Settings page" in `references/notion-schema.md` gives them, holding the schema's
     `schema_version`, `setup_state: in_progress` and `growth_system_page`.
   - **Against an existing system:** write `setup_state: in_progress` to the block, so every other
     skill stops until this run finishes. Add any adopted IDs to the block.

   Everything after this writes into this block, so an interrupted run leaves a Settings page that
   says so and the next run resumes it.
2. **The missing databases**, each a child of the Growth system page, with every property other than a
   relation, with every select option, status group and formula of its table in
   `references/notion-schema.md`. Create them in the order Insights, Learnings, Decisions, Issues,
   Tasks, Projects, Initiatives, Objectives, Teams. After each is created, write its `<name>_database` and `<name>_data_source`
   lines to the block (replacing the old lines of a database that was gone) before creating the next.
   - **Prefix fallback.** Give each database its default `ID` prefix. When Notion refuses a prefix
     because another data source in the workspace holds it, create that database with `GS-` plus
     the default (for example `GS-TSK`) and add a `<name>_prefix` line to the block. When
     the fallback is refused too, stop and tell the user which prefix, and that setup is
     unfinished.
3. **The missing properties and options** on databases that already existed, other than relations
   and other than Initiatives `Quarter` and `Objective` on a Schema version 1 system (item 7).
   Add a formula after the properties it reads. An added property or option is blank on the rows
   already there; no row is written.
4. **The missing relations**, now that every database exists: each as the Relations table gives it,
   with its dual property named there. Where the other side of the pair is already present, add this
   side as a relation to that database, whatever Notion makes of the dual. The Decisions
   self-relation (`Supersedes` with its dual `Superseded by`) is added on the Decisions data source.
   Teams `Objectives` is added on the Teams data source, its dual `Team` appearing on Objectives.
   On a system whose Initiatives still holds the `Objective` select, the Objectives `Initiatives`
   relation is added under item 7 instead, since a relation and a select cannot share a name.
5. **The missing views**: each row of the Views table, a tab on its database, with its columns in
   the order "`ID` first" in `references/notion-schema.md` gives. Give each database created in item
   2 the same order on the table Notion made with it.
6. **The Strategy map page**, as `references/page-layout.md` fixes it, a child of the Growth
   system page. Add `strategy_map_page` to the block.
7. **The version 1 to 2 move**, only where step 3 found it needed, done in this order with each
   sub-step skipped where its result already exists. The Objectives database, its view and its
   Settings lines are items 2 and 5 above, done first.
   1. **Objectives rows.** For each value of the Initiatives `Objective` select in use, create one
      row on Objectives: `Objective` the value, `Quarter` the union of the `Quarter` values of the
      Initiatives carrying it, `Status` Active. Reuse an existing row with that exact title.
   2. **`Quarter`.** Change Initiatives `Quarter` to a multi-select, then read a few Initiatives
      to check its values are kept. Where a value was lost, stop and report as below.
   3. **The relation.** Add the Objectives `Initiatives` relation to Initiatives, its dual on
      Initiatives named `Objective (new)` for now. Relate every Initiative that carries an old
      `Objective` value to the row for that value.
   4. **Read back.** Query Initiatives for those with an old `Objective` value, and check each is
      related to the row titled with that value. **If any Initiative is not related, stop here,
      before the select is deleted:** name each such Initiative and its value, leave the select as
      it is and `setup_state: in_progress`, and say running setup again picks it up.
   5. **Only then** delete the `Objective` select and rename `Objective (new)` to `Objective`. Check
      that Initiatives now shows `Objective` as a relation to Objectives. Where the Initiatives
      `By objective` view lost its grouping with the select, group it by `Objective`.
   6. Where step 3 found the select already deleted, do sub-step 5's rename and nothing else.
8. **The Growth row and each Objective's Team**, only where step 3 found either needed, after item 7
   and with each sub-step skipped where its result already exists. Teams and its relation are
   items 2 and 4 above, done first.
   1. **The Growth row.** Create on Teams one row titled `Growth`, or the name the yes gave, with
      `Lead` and `Members` the person step 3 named, and any members the yes named, found among the
      workspace's people; name in step 7 each one that matched no one. Where step 3 named an existing
      Team, create nothing. Never create a second row.
   2. **Team on each Objective.** Set `Team` to the Team step 3 named on each Objective it listed,
      and on each row item 7 created. An Objective that already has a Team, and every other
      property of every Objective, `Owned by` included, stays as it is.
   3. **Read back.** Query Objectives for those with no `Team`. **If any remains,** name each, leave
      `setup_state: in_progress` and say running setup again picks it up.

Give each page and database this step creates its icon, as the Icons convention in
`references/notion-schema.md` says. Where an icon cannot be set, carry on, and name it in step 7.

When an add fails, stop. Tell the user plainly what was added, what failed and why, leave
`setup_state: in_progress` as it is, and say that running setup again picks the system up where it
stopped. Never delete or undo what was added.

**Done when** every missing item of the Change list exists, the block holds the two page lines and
`<name>_database` and `<name>_data_source` for all nine databases (eighteen lines), plus a
`<name>_prefix` line for each database that used the Prefix fallback, and no row was deleted, none
was created but the Growth row and item 7's Objectives rows, none was edited but an Objective's blank `Team` and
the Initiatives item 7 relates, each page this step created carries its icon and each database it created carries its
icon on its block in the Growth system page, or is noted for step 7, and each view this step created,
and the table Notion made with each database it created, shows `ID` first. Where item 7 ran,
Initiatives `Objective` is a relation to Objectives, each Initiative that held an old value is
related to the row for it, and the old select is gone. Where item 8 ran, Teams holds the Team step 3 named, and no Objective
is without a `Team`.

## 6. Fill the Growth system page and finish

Serves all four principles: the page is where the team first reads what the system runs on.

1. Where step 3 found the Growth system page body missing, write it exactly as
   `references/page-layout.md` fixes it, finding each database, the Strategy map and the Settings
   page by the IDs in the block. Note any callout or column written as plain paragraphs instead,
   for step 7.
2. Where step 3 listed page text items, make each, touching nothing else on either page: replace
   the content under `## How it fits together`, up to the next heading, with the section as
   `references/page-layout.md` fixes it; rewrite each listed grey line in place; delete each listed
   empty heading on the Strategy map. Never rewrite a whole page for them. Write explicit blocks
   (a heading, a callout, a table), since a markdown write can drop them, and fetch each page
   after to read the change back against the layout. Note a table written as paragraphs for step 7.
3. Only where item 1 or item 2 wrote to the Growth system page in this run (a part setup does not own is
   never touched):
   fetch the Growth system page and check that every database, the Strategy map and the Settings
   page whose ID is in the block is on it and not in the trash, since a body write can displace a
   child. Restore any of those in the trash, move any no longer on the page back to it, place each
   as the layout gives it, and check again. Where the check still fails, stop and report as step 5
   does. Then check that each database block that carried an icon before the write still carries
   it, and set any icon the write lost as the Icons convention says. An icon that still will not
   set does not stop the run: note it for step 7.
4. Only then write the schema's `schema_version` and `setup_state: complete`, by changing those two
   lines of the block. It is the last write of the run.

When a write fails, stop and report as step 5 does.

**Done when** the block reads the schema's `schema_version` and `setup_state: complete` and, where
item 1 wrote the body, the page holds every heading of `references/page-layout.md`; each page text
item of item 2 reads back as the layout gives it; where either wrote, the check in item 3 has
passed; and every part of a page that setup does not own is left as it is.

## 7. Close

Tell the user, in the chat:

- **After a build:** that the team Growth exists with them as lead, and that Members on Teams is
  where to add the rest of the team (or, where `Lead` was left blank, that they add themselves
  there). Where the Growth system page is. In a teamspace: name it, and say that
  everyone in it now shares one system, so their skills read and write the same databases. Private
  (no teamspace to put it in, or it could not be placed there in step 5): say so, and that moving it
  into a teamspace or sharing it with teammates lets their skills find it. Give the page's link.
  Notion's Free plan limits blocks once a workspace has two or more members.
- **After a repair:** what was added, each with its database, and that nothing was renamed,
  removed or changed. After the version 1 to 2 move, say how many Objectives rows it created from
  which values and how many Initiatives it related, that `Quarter` now takes several quarters,
  and that the old `Objective` select is gone with every value on a row. After the Teams move, say which Team was used (or created), that each Objective
  with no Team now belongs to it, that Objectives' old `Owned by` column was left with its values and
  is no longer read, and who is its lead. Where the Growth system page was already laid out by
  the user, each database this run added (Teams, and Objectives after a Schema version 1 move) sits
  at its foot: say it can be dragged to the top of Plan. Where page text items ran, say that How it fits together now shows the current
  layout, name each grey line written back and each old Strategy map heading removed, and name any
  old heading that held content and was left. Name each Difference again and say it was left as
  it is. Where step 3 noted the page as private, say so, and that moving it into a teamspace lets the team share it. Give the
  Growth system page's link.
- **Either way:** name any icon that could not be set, so the user can add it by hand, and any part
  of the page written as plain paragraphs instead of callouts or columns. Then name `/to-objectives`
  as the next skill: it agrees the quarter's Objectives, and the planning chain carries on from
  there into Initiatives, Projects and Tasks.

**Done when** the chat message carries the points for the run's kind (where the page is, after a
build; after a repair, each page text item made and each old heading left holding content), any
unset icon or plain-paragraph fallback, the link to the Growth system page, and
`/to-objectives` as the next skill.
