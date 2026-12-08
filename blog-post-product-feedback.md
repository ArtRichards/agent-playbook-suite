# How I turn a product walkthrough into shipped milestones

Lifecycle: active
Role: notes
Project: agent-playbook-suite
Updated: 2026-12-08

When I review a feature, I record my screen while I work through one task. If
I get stuck, I say what I expected to happen and keep going. Later I can show
a coding agent exactly what I clicked and what the app did, even if I don't
yet know what needs to change.

My last 35-minute walkthrough turned up 19 new findings. I wanted to keep all
of them, but only a few needed a developer's attention that week. I use
[product-feedback-workflow](https://github.com/ArtRichards/product-feedback-workflow)
to turn the recording into a report. I choose which findings matter, and an
agent records those decisions in Plane. Once I've agreed on a change, I use
[Agent Playbook Suite](https://github.com/ArtRichards/agent-playbook-suite)
to plan and build it. The triage, tracker and review practices below are my own.
The [first post](https://artrichards.github.io/agent-playbook-suite/blog/)
covers how I use the suite on a multi-week project.

## Record one task from start to finish

I open a staging build, start the screen recorder and pick something a user
would actually want to finish. Before I click, I say what I'm trying to do.
When a screen asks me to check something and I can't tell what it wants from
me, I say that too. I leave the editor closed until I've finished the task.
Otherwise I can spend the rest of the session fixing the first screen and
never find out what happens on the next one.

The feedback tool accepts a recording, a transcript or meeting notes. For a
video, I use a private Google Cloud Storage bucket so Gemini can analyse the
screen and the audio together. I delete the uploaded copy after analysis and
use placeholders for people's names in the report.

The agent writes one Markdown report. Each finding identifies the page and
control, gives the time in the recording, and describes what happened. It
also proposes a change and explains how someone could check it. Here is an
invented example of the detail I want to keep.

> **FB-017. The sync error doesn't identify the calendar that failed.** At
> 07:42, the status line under the calendar connection in Settings →
> Integrations reads “Sync failed.” I ask, “Failed on what?” The proposed
> change is to name the calendar and link to it. To check the message,
> disconnect a calendar, run a sync and see whether the status line names it.

For my reports, I also ask the agent to distinguish what I said from what it
can see me do. In one session the app refused a change and I went on to
confirm the wrong value. I didn't say a word. Someone reading the transcript
would have no reason to look at that step. The frames showed both the
rejected change and the value I confirmed.

I check important details against the recording. In my last session the video
model got a heading, a page count and a button label wrong. A wrong label is
easy to copy into a ticket, where the next developer may waste time looking
for a control that doesn't exist.

## Decide which findings deserve work

Across three walkthroughs in one week I collected 64 findings. To make that
list manageable, I ask the agent for a short entry and a thumbnail for each
finding, sorted by its proposed priority. I can scan the list and open the
full report when I need to see what led to a suggestion.

Each finding gets an ID such as `FB-017`. I keep numbering across sessions.
If I run into the same problem on Thursday that I saw on Monday, the agent
adds Thursday's evidence to Monday's ID. Later I can use that ID to find the
recording, the technical analysis and the milestone that dealt with it.

I assign each entry a priority of Critical, High, Medium, Low or Later. When I
disagree with a proposed fix, I give the agent a short note to keep in my own
words. One of mine was “we don't need a loading indicator, think about how the
pages load”. That gives the developer a different question to investigate
before anyone spends time designing an indicator.

The feedback tool finishes with the report. After triage I use a separate
agent step to create one Plane item per finding through Plane's MCP server.
Another tracker works if the agent can write items and comments and set
priorities and labels. I ask the agent to record three things.

- Start the title with the finding ID. Put the original observation and links
  to the screenshot and issue list in the description.
- Apply the priority I chose and a label for the walkthrough. The label lets
  me see which findings came from a particular session.
- Add later evidence, reviews and decisions as dated comments. Leave the
  original description in place so anyone reading the discussion can see what
  I experienced at the time.

I use the tracker to see who needs to act on an issue. I keep recordings and
customer details private, and version the written reports, screenshots and
analyses in a feedback repository. A link to a particular commit lets a
reviewer work from the same evidence as the person who wrote the analysis.

## Check the proposed fix against the code

I ask for a root-cause analysis on Critical and High findings. That came to
24 analyses for the three walkthroughs. The other findings kept their
priorities and evidence in the tracker, ready for a later decision.

One agent investigates each issue, so several investigations can run at once.
I ask the agent to reproduce the problem, explain what the user was trying
to do, and trace the behaviour to files and lines at a specific commit. It
describes the available fixes and recommends one. A reviewer from a second
model family gets the analysis, report, transcript, screenshots and a
read-only copy of that revision of the code. The reviewer can run the code
with invented inputs to check a claim.

All 24 reviews asked for a revision. Most agreed on the cause and found
something to change in the recommendation or in a fact it relied on. In the
last review, an agent had proposed a status label. The reviewer identified a
case where the app would show that label and tell the user something false.
It also found the same cause in the project's follow-up log a month earlier,
along with my decision to leave it alone. That entry gave me an earlier
proposal to reconsider. I preferred it to the label I was about to approve.

I answer the open questions in chat. The agent dates my answer, copies it
into the analysis, comments on the tracker item and records it in the project
docs. The suite provides `feedback-log.md` for feedback and ideas and
`followup-log.md` for open engineering work. I keep a decision log alongside
them. A fresh Claude Code session can read my original instruction, including
a constraint like “Remember, this is a deterministic tool”, before proposing
another fix.

## Group issues by what the user will be able to do

I start a milestone by describing a change I could check in the product.
Several findings can point to the same change, especially if they affect the
same screen or share a cause. In the calendar example, “I can identify which
calendar failed to sync” is small enough to test. Changing how the product
retries a sync can wait. I also give changes to model instructions their own
small milestone so I can tell which change affected the results when I try
the product again.

I use the suite's
[manage-milestone-tracker skill](https://github.com/ArtRichards/agent-playbook-suite/tree/main/plugins/agent-playbook-suite/skills/manage-milestone-tracker)
to add a row to `milestone-plan.md`. The row gives the milestone a short name
and lists the finding IDs it covers. Each tracker item links back to the
milestone. In the contract I record how much of each finding the change will
resolve. For example, naming the failed calendar would satisfy the message
check above. The suggested link would still need a decision.

To start the work in a fresh session, I give the agent the decision and the
evidence. A prompt for the invented calendar example could be as short as this.

```text
Read CLAUDE.md and the December 8 decision log entry for FB-017 and FB-022.
The analysis is in feedback/2026-12-07/issues/FB-017-sync-failure-not-named/.
When a sync fails, the user should be able to tell which calendar failed.
Keep the existing retry behaviour. Draft the contract and wait for my approval.
```

With [create-milestones](https://github.com/ArtRichards/agent-playbook-suite/tree/main/plugins/agent-playbook-suite/skills/create-milestones),
I review the contract, the test matrix and the implementation log as the agent
works through the ten phases. I confirm each phase before it continues. When
I've settled the scope and want the agent to run those phases unattended, I
use [ship-milestone](https://github.com/ArtRichards/agent-playbook-suite/tree/main/plugins/agent-playbook-suite/skills/ship-milestone).
It runs its own technical and product-use reviews at the end of each of the
first three steps. I decide when to merge to `main`.

## Try the task again on the changed build

On the next walkthrough I repeat the task and check the behaviour I asked
for. If I pass through a screen without commenting, the report records that
I saw it. I keep the issue open until I confirm the fix. In one walkthrough
I tried a design that had looked clear in a wireframe. Its milestone had
merged two days earlier. The first time I used it, I found it confusing. That became
a new finding linked to the milestone, so the next developer could see both
what I'd approved and what went wrong in use.

For a weekend tool with three obvious problems, I'd write them down and fix
them. Recording takes attention, checking frames takes time, and independent
reviews require access to both model providers. Even the fastest of my 24
reviews took eight minutes. I spend that time when someone else will have to
pick up the work or when choosing the wrong fix could cost a milestone.

## Try it on one feature

Start with ten minutes in one flow you know well. For the recording and
report, follow the private-bucket setup in the
[feedback tool's README](https://github.com/ArtRichards/product-feedback-workflow#readme).
Read the findings and choose one you want to act on.

To plan that change in Claude Code or Codex, install
[docs-cli](https://github.com/ArtRichards/docs-cli) from PyPI.

```sh
pipx install docs-cli
```

Then install the suite from this repository's marketplace. Run these commands in
your shell for Claude Code.

```sh
claude plugin marketplace add ArtRichards/agent-playbook-suite
claude plugin install agent-playbook-suite@agent-playbook-suite
```

For Codex, use the following commands.

```sh
codex plugin marketplace add ArtRichards/agent-playbook-suite --ref main
codex plugin add agent-playbook-suite@agent-playbook-suite
```

Give the agent the finding ID, the moment in the recording and your decision
about what to change. Ask for a contract you can check by doing the same task
again.
