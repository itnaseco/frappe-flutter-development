# Local-first mobile UX

Use SQLite as the default durable store for new apps. Retain a suitable established store in existing apps. Open authorized cached data immediately, then refresh in the background. Preserve usable records during refresh and display amounts, dates and status from a coherent revision.

Show business status separately from sync status. A leave request can be accepted by Frappe and still await approval. Use explicit labels for drafts, saved on device, waiting to sync, syncing, accepted, action required, failed and conflicted. Announce meaningful changes to assistive technology. Show cached or partial coverage and distinguish no download, empty results, no matches, and revoked access.

Keep drafts, attachments and queued work across process restart. On reconnect replay eligible mutations with the same idempotency key. If the result of an earlier submission is uncertain, show that it is being checked or offer safe retry. Present approval, posting and completion only after Frappe confirms the relevant state. Preserve rejected work where policy permits and explain correction or conflict resolution.

Keep routine sync controls in More or Settings. Show record-specific recovery where needed. Give distinct recovery actions for initial download, expired sessions, denied access, validation failures, partial downloads and failed attachments. Use plain language and keep raw API output and diagnostics out of ordinary UI.
