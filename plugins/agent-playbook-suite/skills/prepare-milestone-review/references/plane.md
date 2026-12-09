# Publish to Plane

Use the project's configured Plane workspace and the linked work item.
Resolve a human-readable ID using `workitem.retrieve_by_identifier` and
confirm project and item identity. List project states with `state.list`
and resolve the configured review state by ID. Leave terminal items for
the owner. If a mapping is ambiguous, record the gap.

1. Read the item's comments and attachments, including subsequent pages.
   Use one stable identifier per project, milestone and work item across
   builds. Store it as the review comment's external ID where supported,
   and include a visible milestone reference in the comment. Reconcile
   previous writes using the saved IDs and the remote list.
2. Upload sanitized screenshots through a supported attachment path or
   publish a durable authorized link. Preserve both Build and Staging labels
   when attaching or linking the screenshots for this finding. The Plane connector's
   `workitem_attachment.upload_from_url` fetches an already public URL
   server-side. For private evidence, use a supported authenticated upload or
   link to an existing reviewer-accessible private location. Keep local-only
   files pending until a reviewer can open them. Verify each attachment
   belongs to the intended item and matches the captured evidence.
3. Create or update the skill's own `workitem_comment` with the finding,
   impact, rationale, reviewer steps, confirmed deployment, staging entry point if known, and evidence.
   Escape text for Plane's HTML comment field. Retrieve the saved comment,
   check the published evidence links and record the comment ID or permalink locally.
4. Re-read the work item. If still eligible, call `workitem.update` with
   the resolved project ID, work item ID and `state` UUID as the only
   changed field. Retrieve the item and record the confirmed state. If
   already Under Review, verify the evidence and finish. If a write times out,
   inspect Plane before repeating it. Keep the existing comment when a
   transition needs a retry.
