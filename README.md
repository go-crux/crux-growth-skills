# Crux Growth Skills

Free skills for your own Claude, written by operators who have scaled ecommerce brands (Fussy,
£2.2M to £22M GMV; DogBuddy, acquired by Rover). Each skill carries one piece of the craft we use
with our clients, such as planning Black Friday from last year's numbers, auditing a landing page
or finding out why a number moved, and runs on your own data inside your own Claude.

The skills work best with a **Crux Growth Brain** connected: a Claude connector that answers
questions from your own warehouse, with your orders, marketing and customers in one place. You
do not need one to install the skills, and each skill below says what it needs.

## Before you start

You need a Claude account and the Claude desktop app. This repository is public, so there is
nothing to request access to and no GitHub account needed.

## Install in the Claude desktop app

1. Click **Customize** in the menu on the left.
2. Select **Plugins**.
3. Click the **Add** dropdown in the top right and choose **Add marketplace**.
4. Select **Add from a repository** and enter this repository's address:

   ```
   https://github.com/go-crux/crux-growth-skills
   ```

5. Press **Sync**.
6. **Crux Growth Skills** now appears in your plugins. Install it if Claude asks.

Ask Claude for the skill in any new conversation, for example "help me plan Black
Friday".

## Install in Claude Code

If you use Claude Code, in the desktop app's **Code** tab or in a terminal, send these two
commands in any folder:

```
/plugin marketplace add go-crux/crux-growth-skills
/plugin install crux-growth-skills@crux
```

Choose **User** when it asks about scope, so the skills are there in every folder you open, and
send `/reload-plugins` if Claude asks you to. Send `/plugin list` to check: `crux-growth-skills@crux`
should be in the list.

## What is in it

**Plan Black Friday** (`plan-black-friday`) plans your Black Friday and the run to Christmas. It
reads how last year's Black Friday went against the year before, tests your November and December
targets against what those years achieved, and shows what has to change if a
target is a stretch. It then takes you through your offer, products, marketing and targets one
question at a time, with a recommendation for each, and you can say "just write it" to accept
them all. You leave with one page for your team: last year's read across five short pages
(overview, offer, marketing, retention and targets) and your plan on a sixth, with a target for
every day of each month you agree, which you can download as a CSV. Nothing is changed in your budget
or your data.

*Needs:* nothing to start. It is best with a Crux Growth Brain connected, and it also works
without one, from your Shopify data plus GA4, Google Ads, Meta Ads and Klaviyo, through connectors
or exports it asks for in one go. If your budget is not in the brain or given, it proposes targets
from last year for you to confirm or change. Ask Claude to plan Black Friday, or send
`/plan-black-friday` in Claude Code.

**Audit landing pages** (`audit-landing-pages`) finds the pages that let your traffic down and
shows what to fix. Ask "which of my landing pages are underperforming?" and it ranks them by what
each is costing you against pages of the same kind on your site. Ask it to "audit this page" with a
link and it scores the page against sixty checks across six ingredients, then gives you the
findings in priority order, the quick wins, and a backlog of tests to run, in one page you can
share with your team. It asks you a few short questions about what your brand will not do or say,
so nothing it recommends breaks your rules. Nothing is changed on your site.

*Needs:* nothing. Give it the link to any page and it audits the page itself. To find your weakest
pages without a Growth Brain, give it a Shopify export of sessions by landing page, and it ranks
them by the orders each is missing. A Crux Growth Brain adds the revenue each page is missing,
traffic by channel and device, and the full funnel, so the audit starts with the step where the
page loses most people. Ask Claude to audit a landing page, or send `/audit-landing-pages` in
Claude Code.

**Diagnose performance** (`diagnose-performance`) finds out why a number moved. Pick the
figure you are judging, such as net sales, orders or profit, and any two periods, such as last
month against the month before, or this quarter against the same quarter last year. It splits the figure into
the levers that build it (visits, conversion and order value, for example), says how much of the
change each lever explains, and names the main driver. It then drills into that driver one level
at a time, by channel, product or customer group, asks you what you think caused it, and
recommends what to do about it, with what to watch and how to check it worked. You leave with one
page for your team: the change, the levers, the drill-down and the recommendations. Nothing is
changed in your ads, your store or your data.

*Needs:* nothing to start. Without a Growth Brain it reads what Claude is connected to (Shopify,
Google Analytics 4, Google Ads or Meta Ads) and asks you for a report export where a lever has no
connector, and it says plainly which levers it could not read. A Crux Growth Brain adds profit
margin, one source for every lever, and the drill-down by channel, product and customer cohort.
Ask Claude why a number moved, or send `/diagnose-performance` in Claude Code.

**Review month** (`review-month`) writes your monthly performance review. It reads the month just
gone against the month before and the same month last year, and covers how you traded, where your
new customers came from and what they cost, how well you keep customers and what they are worth
over time, and what customers spend and which products they buy. You tell it what happened in the
month (a promotion, a launch, a stockout), and it can pull out up to two questions you care about.
You leave with one deck for your team, with a short summary up front, up to three recommendations
for each part, and the three actions to take next month. Give it last month's review and it checks
which of those actions were done. Nothing is changed in your ads, your store or your data.

*Needs:* nothing to start, but it is best with a Crux Growth Brain. Without one it reads what
Claude is connected to (Shopify and your ad accounts) and asks you for a report export where a view
has no connector. The views only a Growth Brain fills, such as lifetime value by order category and
the line items behind your products, are marked in the deck as needing one, and so is any view your
connectors and exports cannot fill. A Crux Growth Brain also adds your budget and profit margin to
the deck where it holds them. Ask Claude for your monthly review, or send `/review-month` in Claude Code.

**Plan ad volume** (`plan-ad-volume`) works out how many new Meta ads to make each month to hold or
reach your budget. It reads, from your own account's history, how many of your new ads become hits
and how long a hit keeps working, and checks whether the ads you have live now are enough for what
you spend. You leave with a monthly creative deep dive for your team: a creative score, how many
new ads your spend needs next month against how many you launch, what is holding you back (making
more ads or making better ones), a slider for other spend levels, a month-by-month plan with the
date each batch has to be live by, and what getting there is worth. You can give it a split of
formats (video and image) and it plans the ads by format, with a short roadmap file to hand to
whoever makes them. It tells you to run it again each month. Nothing is changed in your ads, your
account or your data.

*Needs:* a way to read your Meta ads: a Crux Growth Brain, a Meta Ads connector in Claude, or one
Ads Manager export of the last 180 days at ad level, by day, which it tells you how to download.
Ask Claude how many new Meta ads you need each month, or send `/plan-ad-volume` in Claude Code.

**Audit Meta ads** (`audit-ads`) tells you which of your Meta ads to pause, refresh or iterate on.
It judges every ad on the last 60 complete days, one at a time, by what it costs you to win a new
customer. It compares each ad with the rest of your account and with the ad's own best run, so it
can tell an ad that was never efficient from one that has worn out. It asks you which of your
campaigns are retargeting or aimed at existing customers, because those cost very different
amounts, and which are bought for awareness or leads rather than sales, which it leaves out. It tells you
how it judges before it starts. You leave with one page for your team: the
recommendations ranked by what each is worth a month, and every ad that spent at least 100 (in your
currency) in the last week, with its status. It then asks what you want to do with the recommendations: act on them
now (Claude can make the pauses for you, once you confirm them, if it has a Meta connector that can
change your ads), save them to a file to act on later or pass to a teammate, or leave them. It
then tells you when to run it again.

*Needs:* nothing to start. It is best with a Crux Growth Brain connected, which counts new
customers from your own first orders. Without one it reads a Meta Ads connector if Claude has one,
and otherwise asks you for one export from Ads Manager and tells you the steps; cost per customer
is then Meta's own cost per purchase, and the page says so. Ask Claude which of your Meta ads to
pause, or send `/audit-ads` in Claude Code.

**Set up the growth system** (`setup-growth-system`) gives your growth team a system of its own in
your Notion: a Growth system page holding nine databases, Teams among them, their views, a Strategy map and a Settings
page, with one starter Team, Growth, and no sample rows to delete. It asks you for one confirmation, then builds it. If you already
have one, it checks it against the current design and adds only what is missing, so you can run it
again to repair a system after a deleted property or an interrupted setup. It lists every
change first, and never deletes a row or a value. A system built on an earlier design is brought up to date:
its Objectives become rows of their own, each Objective is given a Team, and the explainer setup wrote on the page is refreshed. It writes only to your Notion, and nothing is changed in your
ads, your store or your data.

*Needs:* a Notion connector in Claude, and nothing else: no Growth Brain. It builds the Growth system page
in a Notion teamspace you choose, so your whole team shares one system. Ask Claude to set up your
growth system, or send `/setup-growth-system` in Claude Code.

**Agree the quarter's Objectives** (`to-objectives`) is the first step of planning your quarter in the
growth system. It first carries, closes or drops last quarter's Objectives, then reads where your
growth model is weakest and what your team has learned, and agrees Objectives for one Team at a time
with you: two to three for a Team, or three to five for the whole company. Each is written to your Notion
against its Team. Nothing is written until you say yes. Objectives already on the quarter are kept, replaced
or re-worded with you, and a first run on a new brand starts from what it can read rather than from a blank page.

**Break the Objectives into Initiatives** (`to-initiatives`) takes the quarter's Objectives and agrees
three to five Initiatives for each, with a Key result, a target and an owner on every one. An Initiative
you have finished counts toward its Objective's three to five, so finishing one does not prompt a replacement.
Run it again over the same plan and it reports what changed rather than writing it twice. Each Initiative is named as its
Key result. It first reviews every live Initiative under an Objective that is no longer Active, marks on the
Strategy map what became of each candidate so a re-run offers only the ones left, and checks that a lagging Key
result's timing fits the Initiatives that feed it. Each kept row and open question is put to you as keep, change
or drop. A feeder line that no longer applies is shown to you and removed on your yes.

**Scope a Project** (`to-projects`) turns an idea, a Project row or a specification into a Project your
team can start: the outcome, the approach, the open questions (each with an owner and a date) and what
done means. An idea too big for one Project is split into a sequence of Projects, the first fully scoped.
What a test will settle is folded into the approach rather than listed as an open question.

**Cut a Project into Tasks** (`to-tasks`) breaks a scoped Project into Tasks, each with what to do,
when it is done, what blocks it, who runs it and a due date scheduled back from the Project's. Work that
tests an idea becomes a fully scoped Experiment with a hypothesis, scored on ICE, with its nearest lever named
and a done-when that checks the scores. A re-cut keeps the scores and lever already set and only suggests a
re-score; it changes them when you ask. An open question that an Experiment will settle is sent back to `to-projects` rather than left blocking a Task.

**Prioritise the board** (`prioritise`) reads your Projects and Tasks against your work-in-progress
limits and says what is stale, stuck or blocked, then proposes what to pull next. It only advises: nothing
on your boards changes until you say yes. It passes over a Project your plan places after one still open, and a
move you name proposes only itself. Where a limit is full it names the card to finish first rather than
proposing a move past it, and proposes one only when you name the card.

*Needs:* the five planning skills above need the growth system in Notion that `setup-growth-system`
builds, and a Notion connector in Claude. A Growth Brain is optional: `to-objectives` and `to-projects`
use one when it is connected, and the other three use none. Ask Claude to agree
your quarter's Objectives, or send `/to-objectives`, `/to-initiatives`, `/to-projects`, `/to-tasks` or
`/prioritise` in Claude Code. Start with `/to-objectives`.

## Getting a Growth Brain

We build each Growth Brain on the brand's own data. To see what one would read for yours, book a
call at [gocrux.io/contact](https://gocrux.io/contact).

## Staying up to date

Claude checks for updates on its own and tells you when it has pulled one. In Claude Code you can
pull one straight away:

```
/plugin marketplace update crux
/plugin update crux-growth-skills
/reload-plugins
```

## Something not working

Email matt@gocrux.io with what you were doing and what Claude said back, which is almost always
enough to spot it.

## Licence

MIT. See [LICENSE](LICENSE).
