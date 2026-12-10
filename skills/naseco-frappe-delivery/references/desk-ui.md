# Frappe Desk forms and pages

## Build the layout with the DocType

- Start with the user's main task and the minimum fields it needs. Map each visible field to a tab, section, and column before writing the definition. Put identity, status, and primary inputs in the first view.
- For a substantial form, create native Tab Breaks for distinct tasks or groups, such as Inspection, Findings, and Review. Use an explicit first Tab Break when its label should replace the default Details tab. Use Section Breaks for related fields within a tab. Keep a short form on one tab.
- Name tabs and sections with familiar business terms. Give layout controls stable, descriptive snake_case fieldnames such as `findings_tab`, `evidence_section`, and `inspection_context_column`. Column breaks usually need only an internal name. Keep layout controls out of API payloads and mobile sync mappings.
- On wide Desk forms, default to two vertical columns for related short inputs. Place the first group before the Column Break and the second group after it. Keep each column coherent and arrange fields in the order users complete them. Start a full-width section for notes, evidence previews, or child tables. Use one column for short sequential tasks or narrow layouts.
- Apply the layout in the ordered DocFields and keep the DocType field order consistent with the definition. Use the app's version-controlled customization mechanism for standard DocTypes. Preserve existing API fieldnames and review placement against existing custom fields. Do not add stored fields solely to fill space.

## Pick the native Desk surface

- Use the Form for editing one record, List View for finding and filtering records, and a Report for analysis. Use a Workspace for navigation and summaries. Reuse native controls, child tables, indicators, form actions, and dialogs where they fit.
- Create a dedicated Desk Page for a distinct workflow such as a review queue across DocTypes. Name the page for the task, such as Inspection Review Queue. Use the supported Page API for filters and actions, link it from the relevant Workspace, and use existing server permission checks. Keep record editing on the canonical Form when that meets the need.
- Match business terms, required inputs, and workflow states across Desk and Flutter. Design each layout for its device and user role. Handle offline capture and sync states through the [Flutter field app guidance](field-apps.md).

## Verify the result

Check the rendered Desk layout at wide and narrow widths using a representative role. Verify tab labels, column order, keyboard focus, required-field errors, child table readability, and access to the primary action. Check permission boundaries for any new page or action. Record which checks ran.

See the Frappe [field types](https://docs.frappe.io/framework/user/en/basics/doctypes/fieldtypes) and [Page API](https://docs.frappe.io/framework/user/en/api/page).
