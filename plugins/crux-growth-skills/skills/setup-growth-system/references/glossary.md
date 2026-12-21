# Glossary

The terms `SKILL.md` and `page-layout.md` use beyond the growth system's own, which are in `growth-system-glossary.md`. Each has one meaning.

- **Change list**: the one message, sent before anything is created or added, naming every page, database, property, option and view the run will add to the user's Notion, and every part of a page setup owns that it will rewrite or remove, and asking for a single yes. Against a Notion with no growth system it names everything; against an existing system it names only what is missing and each page text item. _Avoid_: build list, plan, preview, summary.

- **Difference**: something the live system holds that is unlike `notion-schema.md`: a property of another type, or a relation pointing at another database. It is reported in the Change list and left exactly as it is. _Avoid_: conflict, mismatch, fix.

- **Page text item**: one part of a page setup owns that a repair finds unlike `page-layout.md` and puts right on the one yes: the Growth system page's How it fits together section, a missing or drifted grey line in its Plan column, or an empty `## Objectives` or `## Reasoning` heading an earlier version left on the Strategy map. Only these parts of a page are setup's own; everything else on either page is the user's and is never touched. _Avoid_: page fix, body rewrite.

- **Growth row**: the one row setup creates, the Team `Growth` on Teams, with the person running setup as `Lead` and its only `Members` entry. It is named on the Change list so the one yes can rename it or add members, and it is the stated exception to "no sample rows" (ADR-0025). On a repair it is also the Team every Objective with no Team is set to. _Avoid_: sample row, default team.

- **Prefix fallback**: creating a database with `GS-` plus its default `ID` prefix (for example `GS-TSK`) because Notion allows each prefix on only one data source per workspace and another already holds it; the prefix used is recorded on the Settings page as `<name>_prefix`. _Avoid_: custom prefix, rename.
