# How I turn a product walkthrough into shipped milestones

Lifecycle: active
Role: notes
Project: agent-playbook-suite
Updated: 2026-12-08

You build an app with agents for a month. Then you sit down and use it for half
an hour, and find a lot wrong with it. My last session of that kind gave
nineteen new findings from thirty-five minutes of recording. Without a process,
the agent fixes the five you remember the next morning, in the order you happen
to mention them.

Agents are good at building what a milestone says. They are no help with the
step before that: turning what you saw while using the product into an ordered
list of issues, each with its evidence, and getting the right ones into
milestones without losing why they mattered. That step is a process problem,
and this post describes the process I settled on.

It uses three things: a recorded walkthrough analysed with
[`product-feedback-workflow`](https://github.com/ArtRichards/product-feedback-workflow),
an issue tracker the agent can write to (I use Plane; Linear or any tracker
with an MCP server or an API fills the same role), and the milestone skills of
[Agent Playbook Suite](https://github.com/ArtRichards/agent-playbook-suite).
The suite itself is covered in
[the first post](https://artrichards.github.io/agent-playbook-suite/blog/).
Everything between the report and the milestone is my own practice, not a
feature of either tool. I say so where it matters.

## The loop

| Stage | Output | Who decides |
|---|---|---|
| Record a narrated walkthrough | A screen recording | You |
| Analyse it | One report: findings with evidence | Agent, checked against the recording |
| Number the findings | An issue list in priority order | Agent proposes |
| Triage | A level and a one-line note per issue | You |
| Track | One tracker item per issue | Agent writes, you own |
| Analyse the top issues | Root cause in code, then an independent review | Two different model families |
| Decide | Your words, recorded | You |
| Plan | Milestone rows that name their issues | You, with `manage-milestone-tracker` |
| Build | Shipped milestones | `create-milestones` or `ship-milestone` |
| Record again | The next walkthrough | You |

Three recorded sessions in one week gave me 64 numbered findings. The issues I
rated highest got a root-cause analysis, 24 analyses in all. The rest went into
the tracker with a priority and waited.

## Record yourself using it

Open the product on a staging build, start a screen recorder, and talk. Say
what you are trying to do before you click, and say what you expected when the
result surprises you. "I don't know what I'm supposed to be checking here" is a
finding. So is a stray click on the wrong step.

Two habits make the recording worth more:

- **Go through one whole flow.** A tour of screens finds cosmetic problems. A
  task finds the places where the product stops helping.
- **Don't stop to fix.** The moment you open the editor, the session is over
  and the rest of the flow goes unreviewed.

If the product holds real data, so does the recording. Mine go to a private
bucket for analysis and are deleted from it afterwards, and the written report
uses placeholders for names.

## Turn the recording into one report

`product-feedback-workflow` takes a video, a transcript or meeting notes and
produces one Markdown file. For video it uploads the recording to a private
Cloud Storage bucket, has Gemini analyse the audio and the screen together, and
then checks the evidence before writing. Each finding names the exact page,
section and control, quotes what was said with its time, describes the current
behaviour and the proposed change, and ends with steps to verify the fix.

A finding looks like this (an invented example in the report's format):

```text
### FB-017 — "Sync failed" doesn't say what failed

- Evidence: 00:07:42, Settings → Integrations: "It says sync failed. Failed on what?"
- Where: Settings → Integrations → the status line under the calendar connection
- Now: one fixed sentence for every failure
- Proposed change: name the item that failed, and link to it
- Verify: disconnect the calendar and run a sync. Expected: the line names the calendar
- Priority: P1 (proposed)
```

The tool deliberately stops there. Its README says it creates no tickets, epics
or comments, and needs no tracker credentials. I think that is the right
boundary: the report is evidence, and what becomes work is a decision.

Two things I ask for beyond the default report:

- **Mark what was raised and what was only observed.** A long silent stretch of
  clicking can hide a problem you never mentioned. In one session the app
  refused a change and I confirmed the wrong value anyway, without a word. The
  report caught it from the frames.
- **Check the model's notes against stills.** In my last session the video
  model got screen details wrong: a heading, a page count, a button label. It
  also missed everything I did not say aloud. Its observations are a
  cross-check on the transcript and the frames. They are not the source.

## Give every finding an id that survives

Each finding gets an id, `FB-001` onwards, and the numbering continues across
sessions. When a later walkthrough returns to an old problem, the new evidence
is added to the old id. It does not get a new one.

This sounds like bookkeeping, and it is the piece that holds the rest together.
The id is in the report, in the name of the tracker item, in the folder of the
analysis and in the notes of the milestone row. Six weeks later, "why did we
build this?" has a one-hop answer.

Alongside the report I keep a short issue list: one entry per finding in
priority order, with a thumbnail of the screen. It is the document I triage
from, because the full report is too long to scan.

## Triage is yours

I sort the issues into Critical, High, Medium, Low and Later, and add a note
where the analysis should take a particular direction. The notes are short:
"agreed, let's remove them", "we don't need a loading indicator, think about
how the pages load", "dig deeper, don't just go off the initial suggestion".

The agent records the triage verbatim in its own file. A note is binding scope
for whatever analyses the issue next. This is the cheapest steering I have
found. One line from me changes what a ten-minute analysis looks at.

## One tracker item per issue

Now the tracker. The agent creates one item per finding through the tracker's
MCP server. The rules I use:

- **The name starts with the id:** `FB-017 — "Sync failed" doesn't say what failed`.
- **The description is the finding as reported, with links** to the screenshot
  and the issue list. It is never edited afterwards.
- **Everything learned later is a comment:** new evidence from a later session,
  the root cause, the review's verdict, my decisions in my own words.
- **One label per session,** so "what did the walkthrough of the 7th add?" is a
  filter.
- **Priority comes from the triage,** not from the report's proposal.

Any tracker with ids, labels, priorities and comments will do. What matters is
that the agent can read and write it, and that it is the one place people look
for the state of an issue. The evidence stays in the repository, where it can
be diffed and linked by commit.

## Analyse only what triage put on top

For Critical and High issues, an agent writes a root-cause analysis: the
evidence, reproduction steps, the user's situation at that moment, the cause
traced in code at a pinned commit with `file:line` references, the options and
a recommendation. One agent per issue, in parallel, each writing its own file.

Then a second model family reviews it. The reviewer gets the analysis, the
report, the transcript, the screenshots and a read-only snapshot of the code,
and is told to verify every claim. It can run code against invented inputs.

Every one of the 24 reviews asked for a revision before building. Most accepted
the diagnosis and corrected the recommendation, or a fact it rested on. These
were not style notes. The last review found that a proposed status label could
be false in a case the analysis had not considered. It also found that the
project's own follow-up log had recorded the cause a month earlier, and that I
had decided then to leave it alone. Without the review I would have shipped the
label and never seen the earlier proposal, which was better than mine.

The lesson I took: an agent's analysis of its own codebase reads as finished
long before it is right. A reviewer from another provider, with no stake in the
first answer, is cheap. The fastest of mine took eight minutes.

## Decide, and write the decision down

The analysis and the review end in questions for me. I answer in chat, in
plain words, and the agent records the answers verbatim with the date: in the
analysis, as a comment on the tracker item, and in the project's logs.

The suite gives a project two logs for this: `feedback-log.md` for feedback,
ideas and scope thoughts, and `followup-log.md` for open engineering items. I
keep a decision log beside them. The rule from the first post applies: what
surfaces mid-flight goes into the logs, not into a chat that will be gone
tomorrow.

Verbatim matters. "Remember, this is a deterministic tool" is a different
instruction from the agent's summary of it, and the next session should read
the original.

## An issue is not a milestone

This is where I went wrong at first. Twenty issues do not make twenty
milestones. A milestone is one outcome a user would notice, and it usually
settles several issues, often only in part.

So I group. Issues that change the same screen go together. So do issues with
one cause. A change to what a model is told goes into a small milestone of its
own, because tests cannot validate it and a mixed acceptance run makes odd
results hard to trace. That last rule is my own; the suite does not require it.

Each group becomes a planned row in `milestone-plan.md`, added with
[`manage-milestone-tracker`](https://github.com/ArtRichards/agent-playbook-suite/tree/main/plugins/agent-playbook-suite/skills/manage-milestone-tracker).
The row has a semantic slug, and its notes name the issue ids it settles and
the ones it only touches. The tracker items get a link to the milestone.
Now the link runs both ways.

To start one, I open a fresh session and give it a short prompt that points at
the record, not at a conversation (the same invented example):

```text
Read CLAUDE.md first. Create a milestone for FB-017 and FB-022.
Goal: every failed sync names what failed.
Start from the decision log entry of December 8 and the analysis in
feedback/2026-12-07/issues/FB-017-sync-failure-not-named/.
Not in it: retry behaviour.
Write the contract and stop for my approval.
```

[`create-milestones`](https://github.com/ArtRichards/agent-playbook-suite/tree/main/plugins/agent-playbook-suite/skills/create-milestones)
turns that into a contract, a test matrix and an implementation log, and walks
the ten phases with me confirming each one. When the contract is settled and I
trust the scope,
[`ship-milestone`](https://github.com/ArtRichards/agent-playbook-suite/tree/main/plugins/agent-playbook-suite/skills/ship-milestone)
runs the same phases unattended (`/ship-milestone <slug>`), with its own
cross-provider reviews at the end of its first three steps. Either way, nothing
merges to `main` without me.

My contracts list each issue beside what the milestone claims for it: settles,
settles in part, touches. That table is what keeps a milestone from quietly
dropping the half of an issue that was hard.

## Record again

The loop closes with the next walkthrough, on the build that has the milestone
in it. Two rules for reading it:

- **Silence is not a fix.** If I passed a screen without comment, the report
  lists it as seen and not raised. The issue stays open until I say it is fine.
- **A fix gets first-use feedback too.** One of my design decisions looked
  right on a wireframe and confusing the first time I used it. It came back as
  a new finding against a milestone that had merged two days earlier. That is
  what the loop is for.

## What goes where

| Lives in | What | Why there |
|---|---|---|
| The tracker | The issue, its priority and state, the discussion | It is where people look, and it has ids, filters and notifications |
| A feedback repository | Reports, transcripts, screenshots, analyses, reviews | Evidence should be versioned and linkable by commit |
| The project's docs tree | Decisions, follow-ups, milestone rows and contracts | The next agent session starts from these files |

Each one links to the other two. None of them duplicates the others' content.

## What it costs

- **A recording takes real attention.** Twenty minutes of narrated use is tiring, and the analysis afterwards is not instant.
- **It produces more issues than you can build.** That is the point of triage, and it still feels bad to leave forty items in a backlog.
- **Deep analysis is expensive if you run it on everything.** I run it on the top two levels only.
- **The video model is wrong about details.** Budget for checking stills.
- **You need accounts.** The video path needs a Google Cloud project; the cross-provider review needs both providers authorised.

For a weekend tool, this is too much. Write the three things down and fix
them. It earns its cost when the product has more than one flow, when you are
not its only user, and when a wrong fix costs a milestone.

## Try it

Install [`docs-cli`](https://github.com/ArtRichards/docs-cli) and the suite, as
the first post describes:

```sh
pipx install docs-cli

# Claude Code
claude plugin marketplace add ArtRichards/agent-playbook-suite
claude plugin install agent-playbook-suite@agent-playbook-suite

# Codex
codex plugin marketplace add ArtRichards/agent-playbook-suite --ref main
codex plugin add agent-playbook-suite@agent-playbook-suite
```

Get the feedback tool and follow its README for the one-time Google Cloud
setup:

```sh
git clone https://github.com/ArtRichards/product-feedback-workflow
```

Then pick one flow in your product, record ten minutes of yourself using it,
and ask the agent for the report. Triage what comes back before you fix
anything. The first report is usually enough to show whether your backlog was
the list you had in your head.
