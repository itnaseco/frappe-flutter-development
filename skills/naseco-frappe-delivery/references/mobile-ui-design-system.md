# Mobile design system

Reuse the existing Material theme and approved tokens. Define light and dark semantic roles for surfaces, text, actions, borders, and status. Verify contrast in each theme. Pair state colors with readable labels. Use consistent title, body, supporting, and label text roles and weights. Prefer borders or restrained elevation to separate surfaces.

Use these adaptable defaults for new designs. All measurements are logical pixels.

| Token | Default |
| --- | ---: |
| Spacing grid | 4 |
| Screen gutter and card padding | 16 |
| Related elements | 8 |
| Sections | 24 |
| Button and input radius | 12 |
| Card and popup radius | 16 |
| Minimum touch target | 48 |
| Bottom action padding above safe area | 16 |

Centralize button hierarchy, field decorations, icons, dialogs, sheets, menus, focus and interaction states. Use the available width and text scale to choose layouts. Allow wrapping and growth. Keep focus order aligned with reading order and provide accessible names for icon-only controls.

Promote proven shared widgets into a versioned package such as `naseco_ui` once both apps have exercised their interfaces. Organize components by role, such as theme, record card, status badge, form field, action bar, and error state. Keep API calls, document policies, and sync execution in the app layers.
