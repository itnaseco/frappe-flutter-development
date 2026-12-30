# Mobile UI verification

For each changed flow, test a representative list, detail and action. Record the viewport, text scale, theme, data state, result and any unverified device behavior.

1. Exercise light and dark themes at 320 and about 390 logical pixels wide, enlarged text, and a short landscape viewport. Check touch targets, screen-reader labels, focus order, contrast and wrapping.
2. Open the longest options menu. Assert that the panel clears the toolbar and system insets. Scroll to and invoke the last action. Check that disabled operations remain unavailable.
3. Scroll to the final row. Check its tap target and the gap below the primary action with gesture navigation, a bottom inset and the keyboard open and closed. Repeat during loading, refresh and empty results. Check for movement or overlap.
4. Review a filled list and a sparse one with opaque keys, duplicate titles, dates, amounts and long status labels. Search by an authorized reference and displayed context. Open a result and verify its original identity.
5. Reopen downloaded records offline after restart. Check pending, failed and accepted states and retry without duplicates. Reconnect and verify that refresh preserves pending work and updates the correct row. Run the applicable checks against the authorized site and device. Separate widget tests, rendered previews and real device evidence in the delivery report.

Include 150% text scale and higher supported settings, plus larger phones and tablets where applicable. Exercise forms with long values, inline errors, and the keyboard open. Check focus return and status announcements. Cover rejected submissions, access changes, and lost acceptance responses. Run Flutter analysis and relevant widget and integration tests. Identify emulator, physical device, visual preview, and live Frappe evidence separately.

Require an automated widget test for each changed shared record-row pattern. At 320 and about 390 logical pixels, exercise 150% and the highest supported text scaling with long titles and localized status labels. Assert that the title and badge bounds are horizontally ordered in the reading direction, share the same vertical center within a small tolerance, and remain inside the row. Assert that Flutter reports no layout overflow and that semantics expose the full title and status. Check that opening the row reveals the complete business information omitted from the list.

Translate applicable checks into OpenSpec acceptance scenarios and cite their evidence in implementation reviews. In architecture documentation, record ownership, state transitions, and component boundaries.
