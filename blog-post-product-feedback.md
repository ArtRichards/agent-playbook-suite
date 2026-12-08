# How I turn a product walkthrough into shipped milestones

Lifecycle: active
Role: notes
Project: agent-playbook-suite
Updated: 2026-12-08

My last walkthrough of the app took 35 minutes and turned up 19 issues. I
recorded my screen so I could review each problem later and decide what to
fix first.

I use [Product Feedback Workflow](https://github.com/ArtRichards/product-feedback-workflow)
to make a report from the recording. Each entry says what happened, where it
happened and when to look in the video. I check the details against the
recording, choose a priority and ask an agent to add the issue to Plane, my
issue tracker. If the same problem comes up again, I add the new example to
the existing issue.

For the most important issues, I ask a coding agent to find the cause and
suggest a fix. A second agent checks the suggestion against the code. In one
review, the first agent suggested changing a status message. The reviewer
found a case where the new message would give the user the wrong information.
It also found an earlier proposal in the project notes. I chose that approach
and recorded the decision on the issue.

I group related issues into a milestone with one change I can test. For
example, if a calendar fails to sync, the error message should name the
calendar. I use [Agent Playbook Suite](https://github.com/ArtRichards/agent-playbook-suite)
to plan the work and build the fix. After it ships, I repeat the task and
check the result before closing the issue.

To try this on your own project, record one task and pick one issue from the
report. Install [docs-cli from PyPI](https://pypi.org/project/docs-cli/) and
follow the [suite installation guide for Claude Code or Codex](https://github.com/ArtRichards/agent-playbook-suite#install-the-runtime-cli)
to build your first milestone.
