---
name: prepare-milestone-review
description: Prepare a product review for a merged milestone on request. Confirm deployment after merge to main, save screenshots and feedback context locally, and publish verified evidence to linked tickets before moving them to Under Review.
---

# Prepare milestone review

Run when the operator asks for the post-merge handoff, for example
`/prepare-milestone-review session-storage`. The output is a local review
record and, where linked, a reviewer-ready ticket. **Under Review means a
the milestone is deployed and ready for the reviewer to click through on
staging.** Assume staging and reviewer access are already in place.

## Locate the delivered change

Resolve the project, milestone slug, physical artifact stem and tracker row
using the [milestone tracker contract](../_shared/references/milestone-tracker.md).
Read the linked milestone, implementation log, test matrix and relevant use
cases. Follow explicit finding and ticket IDs to their original reports,
timestamps, issues or internal requests. Distinguish the reported problem,
agreed scope, design rationale and any later inference. Cite the available
source and identify gaps.

Use the project's feedback tool or folder when available. Resolve it from project
instructions, milestone/ticket links or a configured feedback connector. Check
project-local `project-feedback/` or `product-feedback/` and any documented
sibling feedback repository. Use its search/read tools or its README and
session index to find the original dated report, issue analysis, timestamp,
screenshot and verification steps. For `product-feedback-workflow`, consume
the existing `product-feedback-<date>.md` report in the session folder.
Match project, session and finding ID together, since IDs can repeat across
sessions. Follow explicit ticket mappings in these sources. Cite the source
permalink or source path and use the recorded product rationale where
available. For a private report outside the docs tree, use an authorized
permalink or a path in inline code so the managed document passes link checks. Reuse existing analysis without re-ingesting the recording or
publishing original private media. If the tool or folder is absent, use the
milestone and ticket sources available.

## Confirm deployment after merge to main

Find the merge of the full milestone into `main` and record the integrated
revision. For squash or rebase use the revision on `main`. Check the project's
existing deployment history for a successful post-merge deployment of that
revision, or a later `main` revision containing it. The normal deployment
destination is staging. A successful deploy job in the main pipeline is
sufficient, even if the CI system has no environment named “staging”.

Record the deployment run or release ID, its result and the deployed revision.
Use the deploy job's result, not a green build, tests or a skipped deploy.
If the deploy is running, follow the existing run to its outcome when feasible.
If deployment is failed, unconfirmed, or rolled back to a revision missing
the change, save the evidence gathered so far and leave tickets pending.
This is a read-only check. Leave deployments, staging configuration, accounts
and access checks to the existing project workflow.

## Gather the walkthrough evidence

For each visual finding, collect screenshots from **both the build and
staging** whenever possible. On the build side, capture the merged build
locally or use screenshots from its CI artifacts. On the staging side, capture
the same screen on the deployed site using existing access, or reuse a capture
attributable to that deployment. Look for each source independently. Make the
action and sample data comparable so the reviewer can see any difference.

Save both originals separately with source-specific names such as
`calendar-error-build.png` and `calendar-error-staging.png`. Caption each
with its source, revision or build ID, action and observed result. If one
source is unavailable, keep the available capture and note the gap. A missing
second view alone does not block handoff. If the two views disagree about the
feature, record what differs and keep the affected ticket pending. Keep
original feedback images labeled as before-images. For nonvisual work, capture
the relevant command or API response, labeled by source.

Give the reviewer the actions to try, expected outcome and usual staging entry
point when known. A staging screenshot complements the deployment record.
The reviewer performs the acceptance walkthrough.

Keep credentials, personal data and private recording contents out of
shareable artifacts. Cite restricted sources at their existing access level.

## Save the milestone record

Use the [review record template](references/review-record.md). Save one record
per milestone, including when deployment evidence, source material or the tracker is
unavailable. In the project's docs tree, create
`<project-path>reviews/<artifact-stem>.md` with
`docs new notes <project-path>reviews/<artifact-stem> --project <project>`
from the docs root. Reopen that file on reruns. Keep its images under
`<project-path>reviews/<artifact-stem>/`, linked with relative paths. Record
the integrated revision, deployed revision and capture source separately.

Add one body link in the milestone detail section of the live plan and link
back to the archived primary from the review record. Preserve the canonical
tracker row, its complete state and all archived artifacts. Use the bundled
docs workflow to touch edited live docs, index and check the tree. Follow the
project's ordinary docs-branch workflow for versioned records. Save local
progress before publishing and checkpoint per-ticket results as they arrive.

## Hand off each linked ticket

Invocation includes publication to the existing tickets explicitly linked to
this milestone unless the operator requests local-only or draft output. Use
the configured tracker and project. For Plane, follow the
[Plane handoff](references/plane.md). If there is no tracker, finish locally.
If ticket identity or project access is missing, record what is needed.

After confirming deployment, match the evidence to each ticket’s in-scope
findings. Publish one ticket-specific review comment with the original problem
and source, rationale, observed impact, deployment reference, known staging
entry point, steps, expected result and evidence. Keep the original issue description.
Attach the evidence or use durable links accessible to the ticket audience.
Read back the comment and verify the evidence opens before changing state.
Resolve the project's exact Under Review state or explicitly configured
equivalent, re-read the current ticket, change only its state and confirm the
result. Respect a closed ticket or a concurrent human decision. Record an
ambiguous state mapping for the operator.

Reuse this milestone's existing comment and attachments on retry. After an
interrupted or ambiguous write, read back before retrying. Recheck the deployment record
before any pending transition. Preserve reviewer replies. Handle tickets
independently. A failing finding, a missing screenshot upload or unconfirmed
deployment keeps that ticket pending while other demonstrated tickets can
advance. Report the local path, deployment reference, per-ticket outcome and the exact
remaining action, using the [operator interaction guidance](../_shared/references/operator-interaction.md).
