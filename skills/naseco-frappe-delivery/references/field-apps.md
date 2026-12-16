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

## Shared UI

### Form layout standard

- Use shared spacing tokens and theme input padding. For new apps that lack tokens, start with a 4 logical-pixel grid. Use 16 for page gutters, 12 for field content padding, 8 from label to control, 16 between field groups, and 24 between sections. Tune these defaults in the shared theme as device testing requires.
- Left-align labels and input edges in left-to-right layouts. Use directional start alignment so right-to-left layouts mirror correctly. Keep peer fields the same width and align trailing controls to the same inset.
- Default to one column on phones. Use two columns only when the available width fits both fields, their labels, and errors at supported text scales. Keep visual, reading, and keyboard focus order consistent.
- Keep touch targets at least 48 logical pixels on Android. Let fields expand for multiline input, text scaling, and inline errors. Use persistent labels and place helper or error text directly under the relevant field.
- Keep primary actions in a consistent position. Respect safe areas and keyboard insets, and keep the final field and submit action reachable by scrolling.
- Verify a representative form on a narrow phone with enlarged text and the keyboard open. Include an inline validation error and an offline or pending-sync state. Check clipping, alignment, focus order, and action reachability.

- Reuse the app's existing theme, design tokens and widgets first. Put proven cross-app primitives in a versioned shared package such as naseco_ui. Keep business rules, Frappe calls and sync execution outside presentation widgets.
- Standardize form fields, validation feedback, record lists, navigation, attachment capture and status components. Distinguish saved on device, waiting to sync, accepted by the site, action required and conflict. Pair status colors with readable labels and provide recovery actions.
- Check narrow screens, text scaling, keyboard insets, contrast, touch targets and screen-reader semantics. Exercise affected widgets and run device-to-site checks for offline capture, restart, replay without duplicates, rejection, conflicts and attachment recovery as applicable.
