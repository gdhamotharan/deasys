# Screenshot index

Generated from `docs/screenshot-manifest.json` and the last capture run (2026-11-26T16:30:14.945Z, base http://127.0.0.1:5251).
Every image is a plain capture of the fictional demo company (Harbor Pine Trading Co. (Demo)) from a fresh install,
1600 x 900, light theme. Nothing is annotated. Entries marked "not captured" are not in this folder.

Captured: 145 of 168.

| File | Screen | Signed in as | Guide section | Caption | Status |
|---|---|---|---|---|---|
| [01-home.png](01-home.png) | / | admin | 2 | The home screen: your waiting work, notices and quick links. | captured |
| [02-sales-invoices-list.png](02-sales-invoices-list.png) | /sales/invoices | maker | 2 | Sales Invoices: the register with status badges. | captured |
| [03-payment-voucher-filled.png](03-payment-voucher-filled.png) | /vouchers/new/payment | maker | 2 | A payment voucher, filled in before saving. | captured |
| [04-my-task-list.png](04-my-task-list.png) | /tasks | checker | 2 | My Task: the vouchers waiting for your action. | captured |
| [05-bank-reconciliation.png](05-bank-reconciliation.png) | /brs | admin | 2 | Bank Reconciliation (BRS): cleared and not-yet-reflected entries. | captured |
| [06-gst-master.png](06-gst-master.png) | /masters/gst (menu: Transaction > GST > HSN and SAC Rates) | admin | 2 | HSN and SAC Rates: codes with their rates by effective period. | captured |
| [07-reports-menu.png](07-reports-menu.png) | /reports | admin | 2 | Reports: the report families, by group. | captured |
| [08-audit-log.png](08-audit-log.png) | /audit | admin | 2 | Audit Log: who changed what, newest first. | captured |
| [09-roles-permissions.png](09-roles-permissions.png) | /rbac | admin | 2 | Roles and Permissions: tick what each role may do. | captured |
| 10-installer-welcome.png | Windows installer: first page | admin | 4 | The Windows installer, first page. | not captured: the Windows installer wizard is not available in this build (packaging is not in the repository), so there is no screen to capture |
| 11-installer-options.png | Windows installer: install folder and service option | admin | 4 | Choosing the install folder and running DEASys as a Windows service. | not captured: the Windows installer wizard is not available in this build (packaging is not in the repository), so there is no screen to capture |
| 12-service-status.png | terminal: deasys-server service status | admin | 4 | Checking the DEASys service from an elevated PowerShell window. | not captured: terminal capture: needs a real PowerShell or Command Prompt window; this script does not drive a terminal, and the output is not faked |
| 13-config-show.png | terminal: deasys-server config show | admin | 4 | Checking the effective settings. Secrets are masked. | not captured: terminal capture: needs a real PowerShell or Command Prompt window; this script does not drive a terminal, and the output is not faked |
| 14-init-admin.png | terminal: deasys-server init-admin | admin | 5 | Creating the company, first branch and administrator from the command line. | not captured: terminal capture: needs a real PowerShell or Command Prompt window; this script does not drive a terminal, and the output is not faked |
| [15-sign-in.png](15-sign-in.png) | / (not signed in) | admin | 5 | The sign-in page. | captured |
| [16-home-first-sign-in.png](16-home-first-sign-in.png) | / | admin | 5 | The home screen after the first sign-in. | captured |
| [17-change-password.png](17-change-password.png) | /change-password | admin | 5 | Changing your password. | captured |
| [18-invoice-settings.png](18-invoice-settings.png) | /invoice-settings | admin | 6 | Invoice Settings: the company block printed on invoices, GSTIN, write-off and numbering. | captured |
| [19-centre-master.png](19-centre-master.png) | /masters/centres | admin | 6 | Centre Master: the branches of the company (read only in this release). | captured |
| [20-group-master.png](20-group-master.png) | /masters/groups | admin | 6 | Group Master: the account groups that make up the chart of accounts. | captured |
| [21-ledger-master.png](21-ledger-master.png) | /masters/ledgers | admin | 6 | Ledger Master: every ledger, its group and its status. | captured |
| [22-new-ledger-request.png](22-new-ledger-request.png) | /ledger-request/new | maker | 6 | New Ledger Request: asking for a new ledger. | captured |
| [23-ledger-approvals.png](23-ledger-approvals.png) | /ledger-approvals | admin | 6 | Waiting for Ledger Approval: requests waiting for the administrator. | captured |
| [24-financial-year.png](24-financial-year.png) | /period/year | admin | 6 | Year-End Close: the financial years and their status. | captured |
| [25-user-master.png](25-user-master.png) | /masters/users | admin | 6 | User Master: the people who can sign in. | captured |
| [26-user-role-mapping.png](26-user-role-mapping.png) | /masters/roles | admin | 6 | User Role Mapping (menu: Administration > User Role Mapping). | captured |
| [27-numbering-series.png](27-numbering-series.png) | /numbering | admin | 6 | Numbering Series: how each voucher type numbers its vouchers. | captured |
| [28-bank-master.png](28-bank-master.png) | /masters/banks (menu: Masters > Bank Master) | admin | 6 | Bank Master: the banks and their accounts (read only in this release). | captured |
| [29-entity-bank-mapping.png](29-entity-bank-mapping.png) | /masters/entity-bank | admin | 6 | Entity - Bank Mapping: which bank account each branch uses for which purpose. | captured |
| [30-customers.png](30-customers.png) | /sales/customers | maker | 6 | Customers: the people and businesses you sell to. | captured |
| [31-customer-form.png](31-customer-form.png) | /sales/customers/new | maker | 6 | New customer: name, GSTIN, addresses and payment terms. | captured |
| [32-vendors.png](32-vendors.png) | /purchases/vendors | maker | 6 | Vendors: the businesses you buy from. | captured |
| [33-cost-categories.png](33-cost-categories.png) | /cost/categories | admin | 6 | Cost Categories: the groupings for cost centres. | captured |
| [34-cost-centres.png](34-cost-centres.png) | /cost/centres | admin | 6 | Cost Centres: where income and expense is tracked. | captured |
| 35-cost-centre-master.png | /masters/projects | admin | 6 | Cost Centre Master: the single-level cost centre list. | not captured: the Cost Centre Master lists project cost centres (the single-level project list), which the demo does not hold: its cost centres are kept under cost categories (see 34) |
| [36-budgets.png](36-budgets.png) | /cost/budgets | admin | 6 | Budgets: planned amounts by ledger or group, per month or per year. | captured |
| [37-credit-budget-controls.png](37-credit-budget-controls.png) | /cost/controls | admin | 6 | Credit & Budget Controls: warn or block a voucher that goes over. | captured |
| [38-currencies.png](38-currencies.png) | /currency | admin | 6 | Currencies: the base currency and the foreign currencies with their rates. | captured |
| [39-gst-master-add.png](39-gst-master-add.png) | /masters/gst (Add dialog open) | admin | 6 | Adding a GST rate for an HSN or SAC code. | captured |
| [40-tax-ledger-invoice-line.png](40-tax-ledger-invoice-line.png) | /sales/invoices/new | maker | 6 | The tax ledger on an invoice line. | captured |
| [41-tds-payment-panel.png](41-tds-payment-panel.png) | /vouchers/new/payment | maker | 6 | A payment voucher to a party with open bills: the bills it settles are listed once the party is picked. | captured |
| 42-tds-masters-api.png | terminal: GET /api/v1/tds/sections and /api/v1/tds/deductors | admin | 6 | TDS sections and the deductor, read through the API (API-only in this release). | not captured: terminal capture: needs a real PowerShell or Command Prompt window; this script does not drive a terminal, and the output is not faked |
| [43-cheque-books.png](43-cheque-books.png) | /cheques/books | admin | 6 | Cheque Books: the cheque leaves of each bank account. | captured |
| [44-cheque-assign-print.png](44-cheque-assign-print.png) | /cheques/assign | admin | 6 | Cheque Assign and Print: issue a cheque number and print the cheque. | captured |
| [45-post-dated-cheques.png](45-post-dated-cheques.png) | /cheques/post-dated | admin | 6 | Post-dated Cheques: cheques waiting to clear. | captured |
| [46-receipt-form-empty.png](46-receipt-form-empty.png) | /vouchers/new/receipt | maker | 7 | A new receipt voucher, empty. | captured |
| [47-receipt-form-filled.png](47-receipt-form-filled.png) | /vouchers/new/receipt | maker | 7 | The receipt filled in: Fennick Foods (Demo) pays into the bank. | captured |
| [48-contra-form.png](48-contra-form.png) | /vouchers/new/contra | maker | 7 | A contra voucher: moving money between cash and bank. | captured |
| [49-journal-voucher.png](49-journal-voucher.png) | /vouchers/new/journal | maker | 7 | A journal voucher in the line grid. | captured |
| [50-voucher-cost-split.png](50-voucher-cost-split.png) | /vouchers/new/journal (cost split dialog open) | maker | 7 | Splitting a voucher line across cost centres. | captured |
| [51-all-vouchers.png](51-all-vouchers.png) | /vouchers (menu: Transaction > All Vouchers) | admin | 7 | All Vouchers: every voucher, filtered by status. | captured |
| [52-sales-invoice-empty.png](52-sales-invoice-empty.png) | /sales/invoices/new | maker | 7 | A new sales invoice, empty. | captured |
| [53-sales-invoice-filled.png](53-sales-invoice-filled.png) | /sales/invoices/new | maker | 7 | A sales invoice filled in, with totals. | captured |
| [54-invoice-submitted.png](54-invoice-submitted.png) | /sales/invoices/:id | maker | 7 | An invoice submitted for checking. | captured |
| [55-invoice-posted.png](55-invoice-posted.png) | /sales/invoices/:id | approver | 7 | A posted invoice with its voucher number. | captured |
| 56-invoice-reject-reason.png | /sales/invoices/:id (reject dialog open) | checker | 7 | Rejecting an invoice: a reason is required. | not captured: the invoice view has no Reject button in this release (the server supports rejecting an invoice, the screen does not offer it): a product gap |
| [57-invoice-print-view.png](57-invoice-print-view.png) | /sales/invoices/:id (print view) | approver | 7 | The printed invoice (print view). | captured |
| 58-invoice-attachments.png | /sales/invoices/:id (attachments) | maker | 7 | Attachments on an invoice. | not captured: no attachments screen for invoices in this release (attachments are not uploaded yet, per the ledger request screen) |
| [59-credit-notes.png](59-credit-notes.png) | /sales/credit-notes | maker | 7 | Credit Notes: reductions against sales invoices. | captured |
| [60-credit-note-form.png](60-credit-note-form.png) | /sales/credit-notes (New credit note dialog open) | maker | 7 | A new credit note against an invoice. | captured |
| [61-receipts-allocation.png](61-receipts-allocation.png) | /sales/receipts | maker | 7 | Receipts: money received, set against invoices. | captured |
| [62-purchase-bills.png](62-purchase-bills.png) | /purchases/bills | maker | 7 | Purchase Bills: bills received from vendors. | captured |
| [63-purchase-bill-form.png](63-purchase-bill-form.png) | /purchases/bills/new | maker | 7 | A new purchase bill. | captured |
| [64-debit-notes.png](64-debit-notes.png) | /purchases/debit-notes | maker | 7 | Debit Notes: reductions of what we owe a vendor. | captured |
| [65-vendor-payments.png](65-vendor-payments.png) | /purchases/payments | maker | 7 | Payments to vendors, set against bills. | captured |
| [66-recurring-list.png](66-recurring-list.png) | /sales/recurring | maker | 7 | Recurring Invoices: templates that bill on a schedule. | captured |
| [67-recurring-form.png](67-recurring-form.png) | /sales/recurring/new | maker | 7 | A new recurring template. | captured |
| [68-customer-statement.png](68-customer-statement.png) | /sales/statement | maker | 7 | Customer Statement: invoices, notes and receipts with a running balance. | captured |
| [69-overdue-reminders.png](69-overdue-reminders.png) | /sales/overdue | maker | 7 | Overdue and Reminders: who is late, and the reminder letter. | captured |
| [70-vendor-statement.png](70-vendor-statement.png) | /purchases/statement | maker | 7 | Vendor Statement. | captured |
| [71-my-task-approve.png](71-my-task-approve.png) | /tasks (a voucher open) | approver | 7 | My Task: approving a voucher. | captured |
| [72-my-requests.png](72-my-requests.png) | /requests (menu: Transaction > My Requests) | maker | 7 | My Requests: vouchers you sent that are still moving. | captured |
| [73-my-ledger-requests.png](73-my-ledger-requests.png) | /my-ledger-requests (menu: Ledger Request > My Ledger Requests) | maker | 7 | My Ledger Requests: your ledger requests and their status. | captured |
| [74-bulk-transaction.png](74-bulk-transaction.png) | /bulk (menu: Transaction > Bulk Transaction) | approver | 7 | Bulk Transaction: check vouchers before they move. A voucher that cannot move shows the reason. | captured |
| [75-bank-upload.png](75-bank-upload.png) | /bank-upload | admin | 7 | Bank Upload: load a bank statement file. | captured |
| [76-bank-process.png](76-bank-process.png) | /bank-process | admin | 7 | Bank Process before a statement is uploaded: upload the bank's statement first (Bank Upload), then search its lines here. | captured |
| [77-bank-file-neft.png](77-bank-file-neft.png) | /bank-file | admin | 7 | Bank File: NEFT payments for the bank's upload file. | captured |
| [78-calc.png](78-calc.png) | /calc | viewer | 7 | Calc: a quick calculator for amounts. | captured |
| 79-tds-challans-api.png | terminal: GET /api/v1/tds/challans | admin | 8 | TDS challans recorded for the quarter (API-only in this release). | not captured: terminal capture: needs a real PowerShell or Command Prompt window; this script does not drive a terminal, and the output is not faked |
| 80-tds-returns-api.png | terminal: GET /api/v1/tds/returns/26Q?format=csv | admin | 8 | TDS return data for review (API-only; not a filing file). | not captured: terminal capture: needs a real PowerShell or Command Prompt window; this script does not drive a terminal, and the output is not faked |
| [81-day-close.png](81-day-close.png) | /period/day | admin | 8 | Day Close: close a branch's day so that nothing more posts to it. | captured |
| [82-day-close-reopen.png](82-day-close-reopen.png) | /period/day (Reopen day dialog open) | admin | 8 | Reopening a closed day. | captured |
| [83-forex-revaluation.png](83-forex-revaluation.png) | /forex/revaluation | admin | 8 | Forex Revaluation: the USD closing rate at a date. The demo holds no foreign-currency balances, so nothing is revalued. | captured |
| [84-interest-settings.png](84-interest-settings.png) | /interest/settings | admin | 8 | Interest Settings: rates and rules for charging interest on overdue balances. | captured |
| [85-interest-statement.png](85-interest-statement.png) | /interest/statement | admin | 8 | Interest Statement: the interest computed for a period. | captured |
| [86-year-end-close.png](86-year-end-close.png) | /period/year (Close year dialog open) | admin | 8 | Year-End Close: a year cannot be closed while vouchers in it are not authorised (13 are waiting in the demo). | captured |
| [87-report-trial-balance.png](87-report-trial-balance.png) | /reports (open the Trial Balance family) | admin | 9 | Trial Balance run with data. | captured |
| [88-report-profit-and-loss.png](88-report-profit-and-loss.png) | /reports (open Profit and Loss) | admin | 9 | Profit and Loss statement. | captured |
| [89-report-balance-sheet.png](89-report-balance-sheet.png) | /reports (open Balance Sheet) | admin | 9 | Balance Sheet. | captured |
| [90-report-debtors-ageing.png](90-report-debtors-ageing.png) | /reports (open Debtors Ageing) | admin | 9 | Debtors Ageing: what customers owe, by age. | captured |
| 91-report-cost-centre-summary.png | /reports (open Cost Centre Summary) | admin | 9 | Cost Centre Summary. | not captured: the Cost Centre Summary has no rows: no voucher in the demo carries a cost centre line |
| 92-report-budget-variance.png | /reports (open Budget Variance) | admin | 9 | Budget Variance: budget against actual to date. | not captured: the Budget button of Cost Centres and Budgets opens the Budgets master, not the Budget Variance view (a product gap in the report menu) |
| 93-report-drill-down.png | /reports (a figure clicked to drill down) | admin | 9 | Drilling down from a report figure to its vouchers. | not captured: the drill-down needs a ledger row in a run report; the Trial Balance returns no ledger rows in this build (see the product problems) |
| [94-report-export-menu.png](94-report-export-menu.png) | /reports (a report open with its export controls) | admin | 9 | Exporting a report and printing it. | captured |
| 95-saved-reports-api.png | terminal: GET /api/v1/reports/saved | admin | 9 | Saved report definitions, read through the API (API-only). | not captured: terminal capture: needs a real PowerShell or Command Prompt window; this script does not drive a terminal, and the output is not faked |
| [96-user-edit-password-reset.png](96-user-edit-password-reset.png) | /masters/users (Edit user dialog open) | admin | 10 | Resetting another user's password. | captured |
| 97-backup-terminal.png | terminal: deasys-server backup | admin | 10 | Taking a backup of the database. | not captured: terminal capture: needs a real PowerShell or Command Prompt window; this script does not drive a terminal, and the output is not faked |
| 98-restore-terminal.png | terminal: deasys-server restore | admin | 10 | Restoring a backup into an empty database. | not captured: terminal capture: needs a real PowerShell or Command Prompt window; this script does not drive a terminal, and the output is not faked |
| 99-log-folder.png | terminal: log folder listing | admin | 10 | The log folder: deasys.log and the rotated files. | not captured: terminal capture: needs a real PowerShell or Command Prompt window; this script does not drive a terminal, and the output is not faked |
| [100-about.png](100-about.png) | /about | admin | 10 | About DEASys: the version and the licence. | captured |
| [101-api-key-created.png](101-api-key-created.png) | /admin/integrations/keys (Create an integration key, then the key shown once) | admin | 11 | Creating an integration key: the secret is shown once. | captured |
| [102-api-key-list.png](102-api-key-list.png) | /admin/integrations/keys | admin | 11 | Integration Keys: prefix, source system, status; the secret is never shown again. | captured |
| [103-inbox-list.png](103-inbox-list.png) | /admin/integrations/inbox | admin | 11 | Integration Inbox: messages with status, and the reasons for rejected ones. | captured |
| [104-webhook-create.png](104-webhook-create.png) | /admin/integrations/webhooks (new subscription) | admin | 11 | Creating a webhook subscription: the signing secret is shown once. | captured |
| [105-webhook-deliveries.png](105-webhook-deliveries.png) | /admin/integrations/webhooks (Deliveries of a subscription) | admin | 11 | Deliveries of a subscription: none yet, because the demo subscription is disabled. | captured |
| [106-error-unbalanced-journal.png](106-error-unbalanced-journal.png) | /vouchers/new/journal (after Submit with unequal lines) | maker | 12 | A voucher that does not balance is refused. | captured |
| 107-error-day-closed.png | /vouchers/new/payment (a date in a closed day) | maker | 12 | Posting to a closed day is refused. | not captured: the closed-day message is not reached on the payment form: it first asks for cheque or online details (a product problem, also for a cash ledger); not captured |
| [108-error-sign-in-locked.png](108-error-sign-in-locked.png) | / (sign-in after repeated failed attempts) | none | 12 | Sign-in is paused after repeated failed attempts. | captured |
| [109-first-run-welcome.png](109-first-run-welcome.png) | first-run wizard: Welcome (no user exists yet, before sign-in) | none | 5 | First-run wizard, step 1: Welcome. | captured |
| [110-first-run-organisation.png](110-first-run-organisation.png) | first-run wizard: Organisation (step 3) | none | 5 | First-run wizard: the organisation name. | captured |
| [111-first-run-branch.png](111-first-run-branch.png) | first-run wizard: First branch (step 4) | none | 5 | First-run wizard: the first branch (centre). | captured |
| [112-first-run-administrator.png](112-first-run-administrator.png) | first-run wizard: Administrator (step 5) | none | 5 | First-run wizard: the administrator and the password rules. | captured |
| [113-first-run-financial-year.png](113-first-run-financial-year.png) | first-run wizard: Financial year and currency (step 6) | none | 5 | First-run wizard: financial-year start and base currency. | captured |
| [114-first-run-review.png](114-first-run-review.png) | first-run wizard: Review (step 7) | none | 5 | First-run wizard: review, then Create. | captured |
| [155-first-run-terms.png](155-first-run-terms.png) | first-run wizard: Terms and conditions (step 2, read and accepted with the checkbox) | none | 5 | The first-run wizard: the terms and conditions, which must be read and accepted before the set-up continues. | captured |
| [115-next-steps.png](115-next-steps.png) | /next-steps (opened by URL in this release; no menu item yet) | admin | 6 | Next steps: the setup checklist after the first start, each item opens its screen. | captured |
| [116-gst-setup.png](116-gst-setup.png) | /gst/setup (menu: Transaction > GST > GST Setup) | admin | 6 | GST setup: turn GST on for the company and set the round-off rule. | captured |
| [117-gst-registrations.png](117-gst-registrations.png) | /gst/registrations (menu: GST > GSTIN Registrations) | admin | 6 | GSTIN registrations: the GSTIN of the company and its branches, with the period each is valid. | captured |
| [118-gst-states.png](118-gst-states.png) | /gst/states (menu: GST > State Codes) | admin | 6 | State codes: the seeded table read by the GSTIN and place-of-supply rules. | captured |
| [119-gst-tax-ledger-mapping.png](119-gst-tax-ledger-mapping.png) | /gst/tax-ledgers (menu: GST > Tax Ledger Mapping) | admin | 6 | Tax ledger mapping: which ledger each tax amount posts to, by head and side. | captured |
| [120-gst-itc-ledgers.png](120-gst-itc-ledgers.png) | /gst/itc (menu: GST > ITC Ledgers) | admin | 8 | ITC ledgers: the electronic credit, cash and liability balances of a registration. | captured |
| [121-gst-itc-reversals.png](121-gst-itc-reversals.png) | /gst/itc/reversals (menu: GST > ITC Reversals) | admin | 8 | ITC reversals: credit given back, with the reason. | captured |
| [122-gst-payment-challans.png](122-gst-payment-challans.png) | /gst/itc/challans (menu: GST > Payment Challans) | admin | 8 | GST payment challans: record a payment from the credit ledgers and cash. | captured |
| [123-gst-non-payment.png](123-gst-non-payment.png) | /gst/itc/non-payment (menu: GST > Non-payment (180 days)) | admin | 8 | Non-payment exceptions: purchase bills unpaid after 180 days. None in the demo at this date. | captured |
| [124-gst-returns.png](124-gst-returns.png) | /gst/returns (menu: GST > GST Returns) | admin | 8 | GST returns: the tie-out checks for a return and period. | captured |
| 125-gst-return-filed.png | /gst/returns (Mark as filed dialog open) | admin | 8 | Marking a frozen return as filed. | not captured: the Mark as filed dialog opens from a GST return that has been prepared; the demo has no prepared return |
| [126-gst-filing-calendar.png](126-gst-filing-calendar.png) | /gst/calendar (menu: GST > Filing Calendar) | admin | 8 | GST filing calendar: due dates by return and period, with status. | captured |
| [127-gst-late-fee.png](127-gst-late-fee.png) | /gst/calculators (menu: GST > Late Fee and Interest) | admin | 8 | Late fee and interest calculators. | captured |
| [128-gstin-check.png](128-gstin-check.png) | /gst/gstin (menu: GST > GSTIN Check) | admin | 8 | GSTIN check: the shape and check character of a GSTIN. | captured |
| [129-gst-recon-import.png](129-gst-recon-import.png) | /gst/recon (menu: GST > GSTR-2A/2B Reconciliation): Import the portal file | admin | 8 | GSTR-2A or 2B reconciliation: import the portal JSON. | captured |
| 130-gst-recon-results.png | /gst/recon (Results and Match to a purchase bill) | admin | 8 | GSTR-2A and 2B reconciliation results, with a match to a purchase bill. | not captured: needs a GSTR-2A/2B portal file imported first; the demo holds no portal file |
| [131-einvoice-pending.png](131-einvoice-pending.png) | /gst/einvoice (menu: GST > E-invoice and E-way Bill): E-invoice pending | admin | 8 | E-invoice pending: no invoice in the demo needs an IRN, because the company's turnover is under the e-invoice threshold (the list includes those not required). | captured |
| [132-einvoice-payload.png](132-einvoice-payload.png) | /gst/einvoice/:invoiceId (E-invoice for an invoice) | admin | 8 | E-invoice payload and IRN result for one invoice. | captured |
| [133-eway-bill.png](133-eway-bill.png) | /gst/einvoice (E-way bill section) | admin | 8 | E-way bill: the Part A payload built for one invoice, with the problems that stop it (here the unit code). | captured |
| [134-invoice-gst-preview.png](134-invoice-gst-preview.png) | /sales/invoices/new (GST preview) | maker | 7 | A sales invoice with the live GST preview. | captured |
| [135-party-gst-profile.png](135-party-gst-profile.png) | /sales/customers/:id (GST tab) | maker | 6 | Customer GST profile: GSTIN, registration type and place of supply. | captured |
| [136-invoice-irn-block.png](136-invoice-irn-block.png) | /sales/invoices/:id (E-invoice (IRN) block) | approver | 7 | A posted invoice with its IRN and signed QR text. | captured |
| [137-tds-rates.png](137-tds-rates.png) | /tds/rates (menu: Administration > TDS Rates) | admin | 6 | TDS Rates: the rate of each section and deductee type, with the period. | captured |
| [138-tds-parameters.png](138-tds-parameters.png) | /tds/parameters (menu: Administration > TDS Parameters) | admin | 6 | TDS Parameters: surcharge, cess, the no-PAN rate and interest percentages. | captured |
| [139-tds-deductor.png](139-tds-deductor.png) | /tds/deductor (menu: Administration > TDS Deductor) | admin | 6 | TDS Deductor: the company or branch that deducts, with its TAN and payable ledger. | captured |
| [140-tds-deductee-profiles.png](140-tds-deductee-profiles.png) | /tds/deductees (menu: Administration > Deductee Profiles) | admin | 6 | Deductee profiles: PAN, deductee type and default section. | captured |
| [141-tds-deductions.png](141-tds-deductions.png) | /tds/deductions (menu: Transaction > TDS Deductions) | admin | 8 | TDS deductions: each deduction with its tax and deposit status. | captured |
| [142-tds-challans.png](142-tds-challans.png) | /tds/challans (menu: Transaction > Challans) | admin | 8 | TDS challans: deposits and the deductions each one pays for. | captured |
| [143-tds-return-data.png](143-tds-return-data.png) | /tds/returns (menu: Transaction > TDS Return Data) | admin | 8 | TDS return data for the 26Q return: deductions and challans for review (not the statutory filing file). | captured |
| [144-tds-certificates.png](144-tds-certificates.png) | /tds/certificates (menu: Transaction > Certificates (16A, 27D)) | admin | 8 | Certificates: Form 16A and 27D view for one deductee. | captured |
| [145-tds-summary.png](145-tds-summary.png) | /tds/summary (menu: Transaction > TDS by Section) | admin | 8 | TDS by Section: payable, deposited and pending per section. | captured |
| [146-tds-exceptions.png](146-tds-exceptions.png) | /tds/exceptions (menu: Transaction > TDS Exceptions) | admin | 8 | TDS exceptions as of the date shown: none. Late or short deposits are listed here. | captured |
| [147-integration-how-to-connect.png](147-integration-how-to-connect.png) | /admin/integrations/connect (menu: Administration > How to Connect) | admin | 11 | How to Connect: the steps for an integrator, with examples. | captured |
| [148-saved-reports.png](148-saved-reports.png) | /reports/saved (menu: Reports > Saved Reports) | admin | 9 | Saved Reports: report views kept with their filters. | captured |
| 149-export-format-options.png | /reports (a report open; Export format dropdown) | admin | 9 | Export formats: CSV, Excel (.xlsx), Print view (HTML) and Print view (PDF). | not captured: the export format choice sits in the save-view dialog; not driven by this script yet |
| 150-drill-down-statement.png | /sales/statement (a row clicked to drill down) | maker | 9 | Drilling down from a statement row to its voucher lines. | not captured: the customer statement opens for a customer chosen in its filter; the drill-down row is not driven by this script yet |
| [151-menu-gst-group.png](151-menu-gst-group.png) | / (left menu, Transaction section, GST group expanded) | admin | 6 | The GST group in the Transaction menu. | captured |
| [152-menu-administration-section.png](152-menu-administration-section.png) | / (left menu, Administration section) | admin | 6 | The Administration section of the menu. | captured |
| [153-masters-index.png](153-masters-index.png) | /masters (menu: Masters) | admin | 6 | Masters: the master lists of the company. | captured |
| [154-invoice-post-to-ledger.png](154-invoice-post-to-ledger.png) | /sales/invoices/:id (Post to ledger button) | approver | 7 | An approved invoice with the Post to ledger button. | captured |
| [156-connectors-settings.png](156-connectors-settings.png) | /admin/integrations/connectors | admin | 6 | API connectors (off by default): one card per external system, with its address, its sign-in and its enable switch. | captured |
| [157-portal-answer-files.png](157-portal-answer-files.png) | /gst/portal-responses | admin | 8 | Portal answer files: upload the answer a portal or the TDS challan record gave back. | captured |
| [158-bank-response-upload.png](158-bank-response-upload.png) | /bank-response | admin | 7 | Bank response: upload the bank status file for a NEFT payment file and map its columns. | captured |
| [159-gstr9-working-data.png](159-gstr9-working-data.png) | /gst/gstr9 | admin | 8 | GSTR-9 working data: the year as JSON or one CSV, for the filer and the tax adviser. Not the portal file. | captured |
| [160-invoice-email-dialog.png](160-invoice-email-dialog.png) | /sales/invoices/:id | approver | 7 | E-mail an invoice: the invoice PDF is attached to the message. Needs SMTP settings first. | captured |
| [161-category-master.png](161-category-master.png) | /masters/categories | admin | 6 | Category Master: the ledger categories that the Category Analysis reports read. | captured |
| [162-signin-network.png](162-signin-network.png) | /admin/signin-network | admin | 6 | Sign-in networks: an optional list of addresses that may sign in, off by default. | captured |
| [163-my-task-status.png](163-my-task-status.png) | /tasks | checker | 2 | My Task status list: the vouchers in the status you choose (here, waiting for checker). | captured |
| [164-manual-reversal.png](164-manual-reversal.png) | /vouchers (an authorised voucher open, Reverse opened) | admin | 7 | Manual reversal: reverse an authorised voucher; the reversal goes through the approval steps. | captured |
| [165-voucher-config-admin.png](165-voucher-config-admin.png) | /admin/voucher-config | admin | 7 | Voucher configuration: the fields a voucher type shows, requires or defaults, by role and by branch. | captured |
| [166-dimension-rules-tester.png](166-dimension-rules-tester.png) | /admin/dimensions (Tester section) | admin | 7 | Dimension rules: the rule list, and the tester that shows which rules apply to a voucher line and why (empty in the demo). | captured |
| [167-screen-config-admin.png](167-screen-config-admin.png) | /admin/screen-config | admin | 7 | Screen configuration: which fields of a screen are shown, required, read only or defaulted, for each role and branch. | captured |
| [168-module-switcher.png](168-module-switcher.png) | / (left menu, module list open) | admin | 1 | Module switcher: one button in the left menu opens the list of modules. | captured |
