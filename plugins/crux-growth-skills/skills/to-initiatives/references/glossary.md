# Glossary

The terms `SKILL.md` and `initiatives-layout.md` use beyond the growth system's own, which are in `growth-system-glossary.md`. Each has one meaning.

- **The quarter**: the quarter this run plans Initiatives for, written `2027 Q1`. The user names it; otherwise it is the quarter the newest Active Objective holds, which is the one `/to-objectives` last agreed. _Avoid_: period, cycle, sprint.

- **The quarter's Objectives**: every Objective at `Status` Active whose `Quarter` holds the quarter. They are the plan this run breaks down. _Avoid_: goals, the plan.

- **Carried Objective**: one of the quarter's Objectives whose `Quarter` also holds an earlier quarter. Its Initiatives from that earlier quarter are reviewed first. _Avoid_: old objective, rollover.

- **Carry review**: step 3, where each Initiative at a `Status` other than Done is Carried, closed as Done, or closed as Dropped, before any new Initiative is drafted. It covers an Initiative whose `Quarter` does not hold the quarter and which sits under a Carried Objective or an Objective no longer Active, and one whose `Quarter` holds the quarter but whose `Objective` is not Active. Carrying an Initiative under an Objective no longer Active re-points `Objective` to one the user names; where `Quarter` already holds the quarter, that re-point is the whole of the Carry. _Avoid_: clean-up, triage.

- **Dropped Initiative**: an Initiative the team stops without finishing. Initiatives has no Dropped status, so it is set to Done and its `Why` gains the line `Dropped <quarter>: <reason>`. _Avoid_: cancelled, archived.

- **Live row**: an Initiative at any `Status` but Done whose `Quarter` holds the quarter. Rows on other quarters are history. A Done row on the quarter is not a Live row, so it is never classed, revised or offered for change, but it counts toward its Objective's 3 to 5; a Dropped Initiative does not. _Avoid_: active row, open initiative.

- **Weakest step**: a step of the Growth model whose rate fell furthest in the Comparison, as the quarter's section of the Strategy map names it, at most three. Each Initiative is picked from one. _Avoid_: bottleneck, leak, problem area.

- **Candidate Initiative**: an Initiative idea named under an Objective on the Strategy map, which this run picks up as a draft. _Avoid_: backlog item, idea.

- **Candidate mark**: the text step 6 appends to a Candidate Initiative's line on the Strategy map once the user has settled it: `→ INI-n`, `→ Project under INI-n` or `Not taken: <reason>`. A Candidate Initiative with no Candidate mark is open, and only an open one is offered as a fourth or fifth Initiative. Exact format in `initiatives-layout.md`. _Avoid_: tick, status.

- **Lagging Key result**: the Key result of an Initiative that can only move once other Initiatives deliver, such as a count of signings that depends on an outreach Initiative's meetings. Its page body carries a `Fed by` line, and step 4 tests its `Target date` against the feeders' ramp-up. _Avoid_: dependent KR, downstream goal.

- **Feeder**: an Initiative a Lagging Key result waits on, named on its `Fed by` line; the main one is marked `(main: INI-n)`. The line is the whole record: there is no relation property. A line whose Initiative no longer has feeders is removed in step 6 on the user's yes. _Avoid_: dependency, blocker, input.

- **Level test**: the check on every line of an Initiative's page body: would a second Project under this Initiative need it? If yes it stays on the Initiative, and if only one Project needs it, it belongs on that Project. _Avoid_: altitude test (that is the Objective's own).

- **Named gap**: a field the reads and the user's answers leave without a source, written down as open and put to the user, never filled with the nearest plausible value. _Avoid_: assumption, TBD.

- **Class**: where a proposed Initiative or a live row stands against the Initiatives on the quarter: New, Unchanged, Changed or Unsourced. Step 5 defines each, matching on `INI-n` first and on title only for a draft with none. _Avoid_: status (that is the row's `Status`), diff.

- **Unsourced**: a Class for a live row on the quarter whose `Objective` is blank or sits on another quarter's Objectives. A row under an Objective that is no longer Active is reviewed in the Carry review, so it never reaches this Class. Reported and left alone, never archived. _Avoid_: orphan.

- **Rename**: a proposed title with no `INI-n` that differs from the title of the live row covering the same work (the same Objective and the same Weakest step). A draft that carries an `INI-n` is never a Rename, whatever its title says: a changed number in the title is a Changed field. Never applied silently: the user confirms it. _Avoid_: retitle, re-key.

- **Round**: one message of numbered questions, each with a recommendation worded so that "yes" accepts it, after which the skill waits. "Just write it" accepts every remaining recommendation. _Avoid_: batch, survey.

- **Frontier**: the questions still open after a round: a recommendation the user changed, an answer that raises a new question, or a draft that still fails a test. The grill ends when it is empty. _Avoid_: backlog, parking lot.
