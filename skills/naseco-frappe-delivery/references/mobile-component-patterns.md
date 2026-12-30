# Mobile component patterns

## Lists and actions

Start with the decision the user must make on the list. For each record type, choose a recognizable title, one or two facts that distinguish similar records, a status if useful, and a fallback for incomplete downloads. Use one presentation function for downloaded records, related lists, and pickers where they share the same task. Use only permitted data. Keep the row independent of network calls.

| Record | Title | Useful context |
|---|---|---|
| Customer | Trading or personal name | Customer group and territory |
| Outlet | Shop name | Street, town and default outlet marker |
| Sales order | Customer name | Order number, amount with currency and delivery date |
| Leave | Leave type | Duration with unit and inline approval status. Show the full date range in details. |
| Field visit | Visit outcome or customer | Purpose and capture date |
| Expense | Expense type or claim label | Amount, currency and posting date |

- Keep UUIDs, hashes, local keys and mutation IDs out of labels, subtitles, snackbars and accessibility text. Keep keys intact for search, navigation, links, reconciliation and replay. Retain a human reference where someone uses it to distinguish, quote or reconcile a transaction. Never remove a useful batch, invoice or item code by pattern alone.
- Use explicit field names and a safe fallback. A sparse summary can show the record type and a clearly labeled update date. Keep amounts, units and dates unambiguous. Omit missing values. Never label a modification time as the activity date. Check duplicate names, sparse responses and long names.
- Keep the color-coded status badge horizontally inline with the title across supported widths and text scales. Use a bounded row with a flexible, single-line title and an inline badge whose width is capped. Use concise localized status labels. Ellipsize long titles and, if needed, long badge labels. Reclaim space by reducing decorative icons, chevrons, and gaps before truncating essential text. Keep readable contrast, semantic labels, and touch targets.
- Prioritize concise business facts, such as leave duration with its unit. Put full titles, status descriptions, and date ranges on the document detail page. Expose the complete title and status in accessible row semantics even when the visible text is truncated. Keep sync state distinct from business status and show recovery on the affected record.
- Keep Search and Filters together where they fit. Preserve results and scroll position during refresh. Distinguish no download, no records, no matches, stale data, permission loss and failed sync. Keep saved records usable during connection loss within the offline access policy.
- Place secondary actions in a labeled vertical three-dot button at the trailing edge of the app bar. Keep refresh separate when available. Anchor the floating menu below the toolbar with a visible gap. Use the navigator overlay's safe bounds to limit menu height. Make long menus scroll and keep the last action reachable. Show only permitted actions and recheck permissions on the backend.
- Give a list one clear primary action. Reserve layout space for it so the final row stays visible and tappable. Use a stable surface, a safe area and separate inner padding. Safe-area minimum padding alone can consume the visual gap. Start with 16 logical pixels at the sides and below the action, 12 above it, and a 48-pixel minimum touch target. Account for the keyboard once. Let users dismiss it to restore space on a short screen.
- Define radii, spacing, contrast, focus and disabled states in the shared theme. For a new Material app, try 12 logical pixels for controls and 16 for cards and popup surfaces. Follow the existing design system when it has suitable tokens. Avoid screen-specific overrides and fixed heights that clip text.

Add per-record mappings for employee advances (purpose and amount), stock balances (item, quantity, unit and warehouse), demo farms (farm, host and stage), and complaints (subject, category and priority). Use locale-aware formatting and preserve the currency or unit. Query the authorized downloaded dataset in SQLite and identify partial coverage. Use lazy rendering or pagination for large lists.

Keep refresh immediately before the options button where both apply. Group related actions, separate destructive actions, and restore focus to the trigger after dismissal. Preserve filters, search and scroll when users return from a record. Keep creation actions stable during refresh and in flight, with contextual labels such as **New sales order**.

## Form layout

- Use shared spacing tokens and theme input padding. For new apps that lack tokens, start with a 4 logical-pixel grid. Use 16 for page gutters, 12 for field content padding, 8 from label to control, 16 between field groups, and 24 between sections. Tune these defaults in the shared theme as device testing requires.
- Left-align labels and input edges in left-to-right layouts. Use directional start alignment so right-to-left layouts mirror correctly. Keep peer fields the same width and align trailing controls to the same inset.
- Default to one column on phones. Use two columns only when the available width fits both fields, their labels, and errors at supported text scales. Keep visual, reading, and keyboard focus order consistent.
- Keep touch targets at least 48 logical pixels on Android. Let fields expand for multiline input, text scaling, and inline errors. Use persistent labels and place helper or error text directly under the relevant field.
- Keep primary actions in a consistent position. Respect safe areas and keyboard insets, and keep the final field and submit action reachable by scrolling.
- Verify a representative form on a narrow phone with enlarged text and the keyboard open. Include an inline validation error and an offline or pending-sync state. Check clipping, alignment, focus order, and action reachability.

Use a document header with the business reference and state. Group related records with meaningful counts and avoid duplicate navigation. Provide scrollable child tables, accessible attachment previews, and clear location capture and permission feedback. Mark required fields, distinguish defaults from user input, and preserve unsaved drafts. Show inline errors with a recovery action and move focus to the first error when appropriate.
