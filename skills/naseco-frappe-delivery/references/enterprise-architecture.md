# Enterprise architecture

## Trace operations to ERPNext

Use the [field app guidance](field-apps.md) for offline capture and sync. Frappe authorizes and validates incoming work. Acceptance of a field record and submission of a posting document are separate milestones.

For each workflow, record the source event, the accepted record, the posting trigger if any, the standard ERPNext transaction, and the expected ledger effect. Record the source links and reconciliation evidence. Verify the target site's company rules, permissions, valuation, posting dates, and accounting settings before claiming a ledger effect. Keep approval, submission, and reversal explicit. See [ERPNext perpetual inventory](https://docs.frappe.io/erpnext/perpetual-inventory).

## Govern analytics and AI

Use approved data sources with company and role scope. Record data lineage and freshness for reports and forecasts. Treat recommendations and generated transactions as drafts. Route material actions through the required human or workflow approval and authorized Frappe services. Those services enforce permissions and business rules. Keep a trace from the proposed action to the approval and resulting record. Direct ledger writes are outside this workflow.

## Review examples

| Case | Operational path | Posting and verification |
| --- | --- | --- |
| Field inspection | Flutter saves notes and evidence locally. Sync sends the draft. Frappe validates it and accepts the inspection. | The inspection alone has no ledger effect. Check that replay yields one inspection and that no stock or GL entries arise from acceptance. Link any later approved transaction to its source where needed. |
| Harvest receipt | Frappe accepts the harvest record. An authorized user or workflow approves the inventory receipt. Use the transaction that matches the site's business rules, such as a Stock Entry with purpose Material Receipt. | Submission creates stock ledger entries for the configured stock items. Expect GL impact only where the transaction and company accounting rules call for it, such as applicable perpetual inventory posting. Trace the receipt to the voucher, reconcile warehouse, batch where applicable, quantity and value, and verify expected GL accounts and reversal behavior. Check that replay creates no duplicate receipt. |
