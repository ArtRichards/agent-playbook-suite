---
name: prepare-milestone-review
description: Prepare a product review for a merged milestone on request. Replay its use cases on staging, save screenshots and feedback context locally, and publish verified evidence to linked tickets before moving them to Under Review.
---

# Prepare milestone review

Run when the operator asks for the post-merge handoff, for example
`/prepare-milestone-review session-storage`. The output is a local review
record and, where linked, a reviewer-ready ticket. **Under Review means a
reviewer can click through the demonstrated use case on staging.** Acceptance
belongs to the reviewer.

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

Confirm the entire milestone reached its intended target branch using the
merged PR and integrated commit, or equivalent Git evidence. For squash or
rebase, use the integrated revision from the forge or target history. A
completed tracker row or a merge between steps is insufficient. If integration
is uncertain, record the gap locally and stop before publishing.

## Demonstrate it on staging

Find the staging entry URL and deployed build in project deployment records
or the product's build information. Confirm the deployment contains the
integrated revision, including when staging has advanced. Open the URL using
the intended reviewer role, required flags and shareable sample data. Replay
the original task through its normal entry point. Capture the starting
conditions, actions and visible outcome so another person can repeat them.
Ensure the fixture remains usable or give reproducible setup steps.

Save a small set of real screenshots with captions explaining what each one
proves. Use a genuine before-image if available and suitable for sharing.
For nonvisual work, capture the relevant command or request and response,
and identify the staging workflow a reviewer can open to verify it. If there
is no reviewer-accessible staging path, the evidence is local and the ticket
stays pending. A local replay can help diagnose a gap. Label its environment.
Keep credentials, personal data and private recording contents out of
shareable artifacts. Cite restricted sources at their existing access level.

## Save the milestone record

Use the [review record template](references/review-record.md). Save one record
per milestone, including when staging, source material or the tracker is
unavailable. In the project's docs tree, create
`<project-path>reviews/<artifact-stem>.md` with
`docs new notes <project-path>reviews/<artifact-stem> --project <project>`
from the docs root. Reopen that file on reruns. Keep its images under
`<project-path>reviews/<artifact-stem>/`, linked with relative paths. Record
the integrated revision and the tested staging revision separately.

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

For each ticket, establish that **all of its in-scope findings** pass on the
verified staging build. Publish one ticket-specific review comment with the
original problem and source, rationale, observed impact, staging entry URL,
role, steps, expected result and evidence. Keep the original issue description.
Attach the evidence or use durable links accessible to the ticket audience.
Read back the comment and verify the evidence opens before changing state.
Resolve the project's exact Under Review state or explicitly configured
equivalent, re-read the current ticket, change only its state and confirm the
result. Respect a closed ticket or a concurrent human decision. Record an
ambiguous state mapping for the operator.

Reuse this milestone's existing comment and attachments on retry. After an
interrupted or ambiguous write, read back before retrying. Recheck staging
before any pending transition. Preserve reviewer replies. Handle tickets
independently. A failing finding, a missing screenshot upload or inaccessible
staging keeps that ticket pending while other demonstrated tickets can
advance. Report the local path, staging URL, per-ticket outcome and the exact
remaining action, using the [operator interaction guidance](../_shared/references/operator-interaction.md).
