# Screens and flows

## Page templates
- **List:** title and primary action, filters, table.
- **Detail:** header with number, status and next actions; summary; tabs; activity history.
- **Create/edit:** sectioned form, line items, totals, sticky Save draft / Submit.
- **Dashboard:** few KPIs that lead to action, "needs my attention" first, each number opens the filtered list.
- **Wizard:** only for real sequential steps; show progress and allow going back.

## Navigation
Menu grouped by business module, filtered by permission. Breadcrumbs. Global search by document number. Recent and favourite pages. Deep-linkable filters and tabs.

## Workflow clarity
Documents show a status trail (Draft, Submitted, Approved, Completed), who acts next and why anything is blocked. Offer the logical next step ("Create goods receipt" from an approved PO) and link related documents. Rejection requires a reason.

## Ease of adoption
Use the business's own terms consistently. Short helper text where rules are not obvious. Keyboard support for heavy entry (Enter to add a line, sensible tab order).

## Module patterns
| Module | Key flow | Make prominent |
|---|---|---|
| CRM | lead, opportunity, quote | pipeline stage, next follow-up, owner, timeline |
| Sales | quote, order, delivery, invoice | credit limit, availability, margin if permitted |
| Procurement | requisition, RFQ, PO, receipt, bill | approval state, vendor comparison, pending quantity |
| Inventory | receipt, transfer, issue, count | on hand, reserved, available, reorder level, batch/serial, barcode input |
| Logistics | pick, pack, ship, deliver | delivery status, ETA, exceptions, proof of delivery |
| Production | plan, work order, issue, output | BOM, shortages, progress, scrap, large touch controls |
| Asset management | register, assign, maintain, dispose | custodian, location, next service, depreciation, history |
| ERP shared | masters, approvals, reports, roles | approval inbox, audit trail, role-based views |

These are starting points. The project's real process wins.
