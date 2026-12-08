# What to fix after a product walkthrough

Lifecycle: active
Role: notes
Project: agent-playbook-suite
Updated: 2026-12-08

When you write up a problem from a product walkthrough, include enough detail
for another developer to try the same task. What was the user trying to do?
What did the app show? Keep that description in the ticket as you investigate.
It gives you a way to check the fix even if you change your mind about what
to build.

## Give the developer a place to start

I record my screen while I use the app and run the recording through
[Product Feedback Workflow](https://github.com/ArtRichards/product-feedback-workflow).
It produces a report with a short description of each problem, the control
involved and a timestamp. I check the recording before I file the issue. In
one session the video model misread a heading and a button label. Checking a
few frames kept those mistakes out of the tickets.

Consider a calendar app that shows “Sync failed.” A useful ticket might read,
“After I sync my calendars, the status line in Settings says ‘Sync failed.’
I have two calendars connected and can’t tell which one to check.” A
developer reading that ticket knows why the message matters and how to set up
a meaningful test. With only one calendar connected, the problem would be
easy to miss.

I give each finding an ID and use it in the report, the issue tracker and the
milestone plan. If the same problem shows up in another session, I add the
new evidence to the existing issue. I keep the original description and put
proposed changes in the comments. Someone picking up the ticket later can
see which details came from the walkthrough and which came from the discussion.

## Decide which issues need investigation

Across three walkthroughs I logged 64 findings. I picked 24 for a closer
look and left the rest in the tracker with a priority. Sometimes one sentence
was enough to steer the investigation. On a suggestion to add a loading
indicator, my note asked the agent to look at how the pages loaded. Approving
the indicator at that point would have settled a design question before we
understood the delay.

For each of those 24 issues, one coding agent traced the problem to the code
and proposed a fix. I gave a second agent from a different model family the
same revision of the code, the recording evidence and the proposal. Its job
was to check the diagnosis and find cases where the proposed change would
give the wrong result.

All 24 reviews called for a revision. Most reviewers agreed on the cause. In
one case, the first agent had recommended a new status label. The reviewer
found a case where the label would tell the user something false. It also
found an entry in the project notes from a month earlier. We had already
identified the cause and considered another fix. I chose the earlier proposal
and recorded why. For a mislabeled button I’d check the wording on screen. For a
status message I want someone to check the conditions under which it appears.

## Define how to check the fix

I group issues into a milestone when one change will address them. For the
calendar example, I’d ask for one change. When a sync fails, the message
should name the calendar that failed. Linking to that calendar
and retrying the sync are separate decisions. The developer can finish the
message change without having to guess what either of those features should do.

I use [Agent Playbook Suite](https://github.com/ArtRichards/agent-playbook-suite)
to record the issue IDs and the agreed change in the milestone plan. A fresh
Claude Code session can then pick up the work from those files. In the calendar
example, I’d ask it to test with two calendars connected and one sync failing.
After the change ships, I’d repeat that task and check whether I could identify
the affected calendar from the message alone.

You can try this with one open ticket. Add the moment in the recording that
shows the problem and write down what you should be able to do after the fix.
To build that change with the suite, install [docs-cli from PyPI](https://pypi.org/project/docs-cli/)
and follow the [marketplace setup for Claude Code or Codex](https://github.com/ArtRichards/agent-playbook-suite#install-the-runtime-cli).
