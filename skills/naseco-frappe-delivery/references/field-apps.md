# Flutter field applications

## Site and sync contract

- Identify the Frappe backend app, intended site, authenticated user, company scope, API version and capabilities. Prefer a single configured site unless switching is required. Isolate local records, credentials, cursors and queues by site and user and enforce company scope. Never replay queued writes across sites or accounts.
- Use the existing Flutter architecture and local store. Read from durable local state and atomically save an offline edit with its outbox entry. Track immutable external_id for offline-created records, a separate per-mutation idempotency key, and a server version for detecting conflicts. Map fields and child tables explicitly between Dart and Frappe.
- Persist queued writes across restarts. Retry transient failures with backoff, acknowledge only after server acceptance, and surface rejected or conflicted changes for recovery. Use stable incremental cursors and define deletion, stale data and conflict behavior per entity. Use a durable attachment queue where needed.
- Treat offline capture as provisional. The site confirms submissions, privileged approvals, reservations and stock or financial posting. Preserve authoritative server snapshots offline when applicable. Verify permission revocation and unsupported contract behavior on reconnect without silently discarding pending work.

## Local-first reads

- Persist downloaded Frappe records that the app needs for offline work in its durable local database, scoped to the site, user, and company. Include required child rows and linked reference data so saved records can be opened offline. Store authorized attachments locally when the workflow needs them offline.
- Render lists, details, search, filters, and pickers from the local store on startup and during navigation. A returning user with valid offline access can open downloaded records after an app restart without waiting for a network check or API request. First-time sign-in and initial download require connectivity.
- Refresh in the background when connectivity permits. Apply each sync batch and its cursor in one local transaction. Preserve pending local edits during refresh and apply the entity's conflict and deletion rules. Keep the last usable data if refresh fails.
- Show the last successful sync time and distinguish data that has never downloaded from an empty result and saved data that may be stale. Enforce offline access and retention policies when the user signs out, switches accounts, or loses authorization.
- Verify by downloading representative records, closing the app, enabling airplane mode, and reopening it. Check that lists, details, search, and required linked data work before any successful API call. Then reconnect and verify that changes and deletions refresh without losing queued edits.

## Mobile design and verification

- Read [mobile design system](mobile-ui-design-system.md) and [component patterns](mobile-component-patterns.md) for interface work.
- Read [local-first mobile UX](mobile-local-first-ux.md) for offline, loading, and recovery states.
- Apply [mobile UI verification](mobile-ui-verification.md) to affected flows and carry applicable checks into OpenSpec, architecture, and review.
