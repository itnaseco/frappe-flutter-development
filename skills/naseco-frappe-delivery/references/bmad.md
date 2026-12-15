# BMad workflow

BMad is optional. Inspect the project's installed BMad capabilities and planning artifacts before choosing a workflow. Use the names and artifact locations for that installation. If BMad is unavailable, use the delivery skill's normal modes and the project's existing requirements workflow.

| Activity | NASECO delivery guidance |
| --- | --- |
| Clarify | Inspect current behavior and use [ERP analysis](erp-analysis.md) to resolve business rules, roles, and consequential exceptions. Keep Explore mode read-only. |
| Plan | Size the work by scope and risk. A small, self-contained change can use the installed build workflow. Plan cross-layer work as stories with explicit dependencies and decisions. Apply the [backend](backend.md), [field app](field-apps.md), and [modeling](models.md) guidance where relevant. |
| Build and verify | Build one reviewable story at a time. Link the implementation and test evidence to the story's requirements. Include permissions, offline replay, migration, or device-to-site checks when the change affects them. |
| Learn and adjust | Record rollout findings and update the authoritative requirements when behavior changes. Capture verified project conventions in the existing agent guidance when useful. |

Use the smallest workflow that fits the change. BMad routing follows the user's requested mode and permissions.

## Link stories to OpenSpec

1. Identify one authoritative home for each requirement. When OpenSpec already owns the behavior, keep its requirement and scenarios there. In a BMad-only project, use the BMad artifact that owns the requirement and link to it from the implementation story.
2. In each BMad story, record the implementation scope and link to the exact requirement and relevant scenarios. Use repository-relative paths from the story file. Cite existing requirement IDs or exact headings in the link text. Use anchors when the renderer supports them.
3. Keep the story's dependencies, implementation notes, and evidence links in BMad. Change the canonical requirement first when expected behavior changes, then update affected story links and evidence. After OpenSpec archival, check that links still resolve to the active specification or archived change, as appropriate.

### Example story

**Capture a field inspection offline**

- **OpenSpec requirement** [Offline inspection capture](../../openspec/specs/field-inspection/spec.md#requirement-offline-inspection-capture)
- **Scenarios** [Restart with queued work](../../openspec/specs/field-inspection/spec.md#scenario-restart-with-queued-work) and [Retry after interrupted upload](../../openspec/specs/field-inspection/spec.md#scenario-retry-after-interrupted-upload)
- **Implementation scope** Wire the Flutter inspection draft and attachment queue to the existing Frappe submission contract.
- **Evidence** Record the device test for restart and the integration test for idempotent replay. Link the tests or results when available.

The paths and headings above are illustrative. Resolve links against the actual story location and specification before marking a story ready.

See [How BMad works](https://docs.bmad-method.org/start/how-bmad-works/) for workflow selection.
