# Tasks layout

What steps 4, 5, 6 and 7 write and show, so two Cuts and two brands read the same. The Task bodies and the dates are fixed by `project-contract.md`, an Experiment's by `experiment-scoping.md`. Terms are in `growth-system-glossary.md` and `glossary.md`. Properties are those of Tasks in `notion-schema.md`.

## The proposal table (step 4)

One table, one row per Drafted Task and per existing Task, in Run order. Under it, the Gaps, each with the Task it affects, or `no Task`, and the risks. A Gap is never a `Blocked by` entry: it is reported for `/to-projects` with its fix, and a missing parameter is named by the Task only once it is an Open question.

| Column | Holds |
|---|---|
| # | the position in Run order |
| Task | the title, with its `ID` where it matches a Task already on the board, `New` otherwise |
| Type | Task or Experiment |
| Runs as | Claude or Person |
| Assigned to | the person |
| Due | the date, with its derivation in a few words (`Project Due, 2 working days before`; `after TSK-12 + 1 day`; `verdict date`) |
| Blocked by | each Blocker: an Open question by its wording, a Task by its title; never a Gap |
| Change | `New`; `Updated`, with what the field says now and what it would say, and `body` where its page changes (the lines follow under the table), a blank score or `Lever` filled among its fields; a set score or `Lever` the Cut would give differently is never a field here but a suggestion under the table; `Untouched` (at `To review` or `Done`) |

Existing Tasks that match nothing drafted follow the table under "Not in the Cut, left as they are", each with its `ID`, `Status` and why it matched nothing, and the line that archiving is the user's call.

Risks to name: a Task's `Due` the Project's `Due` cannot hold, a Sitting carrying three or more sign-offs, an Experiment whose Verdict date falls after the Project's `Due`, a Task with no assignee, a Project `Due` blank or lapsed.

## A Task's properties (step 5)

| Property | New Task | Matched Task, updated in place |
|---|---|---|
| `Task` | the title, an action in the imperative, naming the exact object only where it narrows the Project's | unchanged unless the user renames it |
| `Type` | Task or Experiment | as drafted |
| `Project` | the Project (the relation) | unchanged |
| `Initiative` | blank: it is set only on a Task with no Project | unchanged |
| `Runs as` | as drafted | as drafted |
| `Assigned to` | exactly one person, proposed from the Team's `Members`: the Project's `Owned by`, unless the Project names someone else for this Task (an approver, an Open question's owner), else the Team's `Lead`; blank only where the chain reaches no Team and the user names no one, and reported | set where blank; where it holds several people, the one the user chooses; otherwise unchanged |
| `Due` | as agreed | as agreed where it was blank, past or out of line; otherwise unchanged |
| `Status` | `Idea` under a Project at `Idea`; otherwise `Not started` (Ready); the status the user names where they say otherwise | unchanged |
| `Hypothesis`, `Test KPI` | an Experiment only, as `experiment-scoping.md` sets them | as drafted, Experiments only; they match the doc as it will read, a line kept there included |
| `Lever`, `Impact`, `Confidence`, `Ease` | an Experiment only, as `experiment-scoping.md` sets them | kept where already set; a blank is filled from the Cut; where the Cut would set one differently, shown as a suggestion with what it says now, what it would say and why, and written only when the user asks for a re-score |
| `Started on` | today, only on a Task the user asks to start at `In progress` | never written |
| `Outcome`, `Learnings`, `Done on`, `Result` | never written | never written |

A Task needing a Gap is cut too, with the Gap listed against it and not under `Blocked by`. A Task blocked on an Open question or on another Task is cut at the same `Status` as the rest: the block is recorded under `Blocked by`. A Task has a `Started on` only once somebody starts it.

## A Task's body (step 5)

A Task: three `heading_2` blocks, `What to do`, `Done when`, `Blocked by`, each with paragraph or list blocks beneath. An Experiment: the seven in `experiment-scoping.md`. Nothing else is on a new Task's page. `Blocked by` holds one entry per line, or `None`: an Open question by its wording as written on the Project, a Task by its `ID`.

## A Matched Task's body (steps 3 to 5)

It takes the same headings as a new Task's, and never loses what a person put there.

- **Kept word for word, in its nearest section**: notes, comments on progress, ticked boxes, links, files and images, and anything filled in on an Experiment, such as a reading or a part-filled result. What fits no section stays below the last heading.
- **Replaced only where the Project now says something different**: a line of `What to do`, `Done when` or the experiment doc that the Project contradicts, a `None` that gains a Blocker, and a Blocker that is answered or done, with `None` where it was the last. Step 4 shows each one before and after, and it changes on the user's yes.
- **Added where the Cut needs it**: a missing heading, or a line the Project now calls for. Step 4 shows each one.
- **In doubt, kept.** A line that could be the last Cut's or a person's is treated as a person's.
- A body that already says what the Cut says is not rewritten.

## The `## Tasks` section (step 6)

A `heading_2` block `Tasks`, then one `to_do` block per Task in Run order, nothing else. Each reads:

`<mention of the Task page> · <Runs as> · due <date> · blocked by: <each Blocker>`

- The Task is a page mention (a working link that shows its title), never a bare `ID`.
- `blocked by:` is left off a Task with `None`. An Open question is written by its wording, a Task as a mention of its page.
- A Task at `To review` or `Done` is ticked, so a re-cut never unticks built work. Every other Task is unticked.

Its place: below the ten sections and anything left below them, above `## Close-out` and `## Feedback` where either is on the page. On a re-cut the existing `## Tasks` is replaced in place, never repeated.

## The report (step 7)

For the Project: its `ID`, link, `Status` and `Due`. Then one table in Run order: `ID`, Task, Type, Runs as, Assigned to, `Due`, what blocks it, and whether it was created, updated or left untouched. Then:

- the Tasks left as they are, and why;
- every Gap for `/to-projects`, each with the Task it affects, or `no Task`, and its fix: a missing parameter to add as an Open question, or what step 2 says to do with it;
- the Open questions holding Tasks, with owner and date;
- the Person Tasks that others wait on, with who and by when;
- every Decision the user made while scoping an Experiment that binds beyond the Project, to log through the capture skills;
- the risks above, and anything proposed and left waiting, each suggested re-score not written included.

The next move is the first of these that applies:

1. `/do-task` on the first Task in Run order that is unblocked, Ready and has no Gap listed against it.
2. `/to-projects` to close the Gaps, where there are any.
3. The answer to the Open question that holds the first Task in Run order that is not `Done`, with who owes it.
4. `/prioritise` to move the Project to `Prioritised`, where it is at `Idea` and so are its Tasks.
5. The Task in hand that the rest wait on (at `In progress`, `To review` or `Blocked`), with who has it.
6. Closing the Project, where every Task is `Done`.

`/do-task` is coming; until it is installed, a Task named here is the one to start by hand.
