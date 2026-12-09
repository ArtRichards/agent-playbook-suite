---
name: propose-milestones
description: Turn product feedback, walkthrough findings and linked issues into candidate milestones before milestone creation. Use to group a session or backlog by user outcome, identify existing coverage, or carry a selected proposal into the milestone plan.
---

# Propose milestones

Start with the problems people reported. Return a short set of proposals the
operator can select, split, combine or defer. The initial proposal is read-only
and appears in the conversation. A project can use this step before it has
tickets, a milestone name or a docs-backed plan.

## Gather the evidence

Resolve the product and requested session, release or backlog range. Start with
the project's feedback tool or repository. Follow project instructions,
configured feedback search/read tools, linked session indexes, or the documented
`project-feedback/`, `product-feedback/` or sibling checkout. Use existing
`product-feedback-workflow` reports. Inspect the dated session report,
prioritized issue list, related issue analyses, decisions and verification
steps where available. Follow ticket references into the correct project and
read current scope, state and relevant discussion. Keep private recordings
and screenshots at their existing access level.

Use project + session + finding ID as the source identity. IDs may repeat
across sessions. Keep the report path, anchor or timestamp and any explicit
ticket mapping. Distinguish the observation from a proposed remedy and from an
accepted decision. If a tracker is unavailable, continue with the report. If
feedback is unavailable, use supplied issues or notes and state that
limitation. Report what sessions and sources you covered. When no relevant
source is available, ask for the feedback location.

## Group by outcome

For each finding, identify the person, the task they were attempting and what
prevented it. Group findings when the same bounded product change would let
that person complete a coherent task, with one realistic acceptance walkthrough.
Retain all supporting sources for repeated observations. Split independently
valuable outcomes even when they share a screen, component or ticket. If one
ticket contributes to multiple proposals, state the portion each would cover.

Read the project's use cases and current milestone plan when present, using the
[milestone tracker contract](../_shared/references/milestone-tracker.md). Follow
links to existing milestone records when deciding whether scope is planned,
active or already delivered. Suggest refining an overlapping planned milestone,
flag overlap with active work for its owner, and identify reports that may
indicate a regression in delivered work. Separate unresolved problems needing
investigation from candidates ready for planning. Use recorded impact, priority
and dependencies when suggesting order. Make a priority judgment identifiable
as a recommendation.

## Present the proposals

For each candidate, give a meaningful title or slug, the user outcome and
rationale, the included findings and ticket portions with their source
references, relevant exclusions or uncertainties, and a short acceptance
walkthrough with an observable result. Identify its relationship to existing
work. Account briefly for the remaining in-scope findings, including deferred
items and ones already covered. A single finding can justify a milestone.
If a coherent candidate cannot be supported, explain what evidence is missing.

Leave the choice with the operator. Proposal generation alone does not write
the tracker, materialize milestone artifacts, create issues or post comments.
If the operator asks to save proposals for later, respect the requested
location and distinguish candidates from selected work.

## Carry a selection forward

When the operator selects a proposal for the plan, apply their splits,
combinations or scope edits. Re-read the current plan and use
[manage-milestone-tracker](../manage-milestone-tracker/SKILL.md) to insert a
planned row or refine the matching planned entry. Keep the selected user
outcome, walkthrough, scope boundaries and source-to-ticket mappings in that
milestone's live **detail section**. Preserve the canonical table and identity.
Reuse the existing row and source entries on reruns. If the project has no
tracker, return the selection with its sources and use the project's normal
planning or foundation workflow when requested. A selection for planning
does not start implementation.

At materialization and the first durable push, the creation and sync workflows
use the [source handoff](references/source-handoff.md) to carry the mappings
into the milestone and link existing tickets back. Use the
[operator interaction guidance](../_shared/references/operator-interaction.md)
when a real scope or ownership decision remains.
