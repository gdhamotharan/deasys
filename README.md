# DEASys 0.2.0-beta.4

*Accounts, under control.*

**DEASys** (Double Entry Accounting System) is free double-entry accounting software from Creative Global Financial Solutions. It runs on your own computer (Windows 10 or 11, 64-bit; a Linux program is also published) and you use it in your web browser.

> **This is a beta.** It is for evaluation and trial use alongside your existing records. It is not complete, not certified and not compliant with any tax or statutory requirement. Check every figure with your accountant before you file, pay or sign anything.

## What it does

- Double-entry vouchers, with maker, checker and authorizer steps before anything is posted.
- Sales invoices and purchase bills, approved and then posted to the ledger.
- Customers and vendors, with statements, ageing and reminders.
- Receipts, payments, contra and journal vouchers, settled bill by bill.
- GST on invoices, GSTIN and HSN/SAC rates, input tax credit ledgers, return data with tie-out checks, and reconciliation of GSTR-2A and 2B.
- TDS and TCS on payments, with challans, return data for review, and certificates.
- Branches, cost centres and budgets, with warning or blocking controls.
- Several currencies, exchange rates and forex revaluation.
- Bank statements, bank reconciliation and NEFT payment files.
- Financial statements and reports, exported to CSV, Excel or PDF.
- Access period on vouchers, a same-day rule for cash and bank, day freeze, manual reversal, inter-branch balancing, and voucher-type rules per group.
- Day and year close, roles and permissions, role and branch switch, an optional sign-in network list, and an audit log.
- Connection to other systems through API keys, an inbox and webhooks.
- Configuration-driven voucher entry: which fields each voucher type shows, requires or defaults, by role and by branch.
- Financial dimensions (cost centre, profit centre, department, employee and others), with rules that make each one optional, mandatory, hidden or forbidden, checked by the server on every posting path.
- Configurable screen defaults and per-user defaults, and reports by dimension.
- A left-menu module switcher: one button opens the list of modules.

Not included by design: inventory and stock, HR, and payroll computation.

## Screens

All screens show a fictional demo company. [USER-GUIDE.md](USER-GUIDE.md) has many more.

### Home

![The home screen: work waiting for you, drafts and quick links](docs/images/01-home.png)

### Sales invoice with GST

![A sales invoice with its lines, totals and the GST preview](docs/images/53-sales-invoice-filled.png)

### Payment voucher

![A payment voucher with the party, the bank ledger and the amount](docs/images/03-payment-voucher-filled.png)

### Approvals

![My Task: vouchers waiting to be checked](docs/images/04-my-task-list.png)

### My Task status list

![My Task with the status filter set to Waiting for checker, and the vouchers in that status](docs/images/163-my-task-status.png)

### Manual reversal

![Manual reversal of an authorised voucher: the reversal date, the required reason, and the note that the reversal goes through the approval steps](docs/images/164-manual-reversal.png)

### Category master

![Category Master: the ledger categories that the Category Analysis reports read](docs/images/161-category-master.png)

### Sign-in network

![Sign-in networks: an optional list of addresses that may sign in, off by default](docs/images/162-signin-network.png)

### GST returns

![GSTR-3B with its tie-out checks against the books](docs/images/124-gst-returns.png)

### Trial balance

![Trial Balance run for the demo company, with closing debit and credit totals](docs/images/87-report-trial-balance.png)

### Profit and loss

![Profit and Loss summary for the demo company: period and year-to-date amounts for income and expenses](docs/images/88-report-profit-and-loss.png)

### Balance sheet

![Balance Sheet for the demo company, consolidated across its branches](docs/images/89-report-balance-sheet.png)

### Debtors ageing

![Debtors Ageing for the demo company: each customer's open invoices, with outstanding amounts by age](docs/images/90-report-debtors-ageing.png)

### Bank reconciliation

![Bank Reconciliation for a bank ledger: cleared and not-yet-reflected entries](docs/images/05-bank-reconciliation.png)

### Customer statement

![Customer Statement: invoices, credit notes and receipts with a running balance](docs/images/68-customer-statement.png)

### Voucher configuration

![Voucher configuration: for a voucher type, role and branch, which fields are shown, required, read-only or defaulted](docs/images/165-voucher-config-admin.png)

### Dimension rules

![Dimension rules: the rule list, and the tester that shows which rules apply to a voucher line and why](docs/images/166-dimension-rules-tester.png)

### Screen configuration

![Screen configuration: which fields of a screen are shown, required, read-only or defaulted, for each role and branch](docs/images/167-screen-config-admin.png)

### Module switcher

![Module switcher: one button in the left menu opens the list of modules](docs/images/168-module-switcher.png)

## Coverage

DEASys covers part of our published feature list. The current figures, and the list of what is covered, partly built and not built yet, are in [docs/FEATURES.md](docs/FEATURES.md).

## Install

You need Windows 10 or 11 (64-bit), administrator rights for the installer, **PostgreSQL 16 or later** (PostgreSQL 13 is the minimum), an empty database with its login, and a web browser. The installer installs DEASys only. It does not install PostgreSQL.

[INSTALL.md](INSTALL.md) has the step-by-step guide: the SQL that creates the database, a complete connection string, the installer, upgrading from an earlier version (section 5), and uninstalling.

## Documentation

- [USER-GUIDE.md](USER-GUIDE.md): the full guide, with screenshots.
- [INSTALL.md](INSTALL.md): install, upgrade and uninstall.
- [CHANGELOG.md](CHANGELOG.md): what is new and what changed.
- [docs/FEATURES.md](docs/FEATURES.md): the coverage figures and the feature lists.
- [docs/external-systems.md](docs/external-systems.md): the file option and the API option for each external system.
- [docs/images/INDEX.md](docs/images/INDEX.md): the index of the screenshots.
- [LICENSE.txt](LICENSE.txt), [windows/TERMS.txt](windows/TERMS.txt) and [SUPPORT.md](SUPPORT.md).

## Terms and licence

DEASys is free of charge, including for use in your own business. It is distributed in binary form only; the source code is not published. The licence (`LICENSE.txt`) and the terms (`windows/TERMS.txt`) are drafts awaiting legal review. Read them before you install. The installer shows the terms and asks you to accept them.

## What has been tested

The release build is server commit b19df87 (master) with the web interface at 0.2.0-beta.4. The results below are from the verification runs recorded in the server repository (`docs/verification`: regression-config.md, browser-config.md, release-0.2.0-beta.3.md). Each run is dated to the commit it ran on; a run is not repeated here unless it says so.

- **Build:** the web interface builds (`npm run build`); `go build` and `go vet` pass. `go test ./...` was run once on a seeded database after the dimension and voucher-configuration work (verify-reg, commit 156e2e9): 80 packages pass; three failing tests were test-fixture faults, fixed in the tests, not the product.
- **Test suites (regression-config.md, master 156e2e9; pass, fail, blocked):** use-case suite b2 43, 0, 2; a 40, 0, 3 (the first-run cases conflict with the runner's set-up; not a product result); a2 40, 0, 0; a3 40, 0, 2; b 50, 0, 0; b3 30, 0, 0; k 60 of 60; connectors 42, 0, 0; gap-assets 44, 0, 0; gap-integr 52, 0, 0; gap-period 51, 0, 0; gap-statements 38, 0, 0 (11 failures before the balance sheet rule was applied to the expectations, commit f5c6231; the product was not changed); gap-tax 120, 0, 0; part-p1 47; part-p2 78; part-p3 19; the permission matrix 3960 of 3960 cells; isolation 113, 1, 0 (the known failure: administrators see all branches); io 36, 0, 2 (two features not built: Tally XML import and Excel voucher import); integrity part 1 48, 1, 0 (one intermittent ledger-rename check); ops 90, 2, 2 (one environment item, one intermittent item). Integrity part 2 was not run.
- **Security E1 (verify-gs, master 156e2e9):** 196 pass, 1 fail, 6 skip (the earlier record was 195, 2, 6). The failure is an environment item (no script asset for the source-map check). The browser checks in E1 were skipped.
- **Browser run (browser-config.md, master 156e2e9 with the web interface at ca83d52):** the module switcher at 1366 and 390 pixels (all modules listed, no clipped labels, choice and Escape and keyboard work); system postings (bank statement import, pay-run upload, fixed-asset acquisition and depreciation, GST advance receipt and adjustment) pass all three approval steps after the fixes; the dimension rules on the manual journal (refusal at entry and at submit, the forbidden cases, the amount and department rule); the payment screen configuration, the user's own default and its reset, and the role-specific rows; the sales invoice, credit note, recurring invoice and purchase bill with profit and cost centres; the rule explanation (the tester's text); the trial balance and ledger report by dimension, whose totals tie to the trial balance; the screen configuration, voucher configuration and dimension rules screens open without errors.
- **Not covered by the browser run:** customer statement; bank reconciliation; TDS on bills; GST return figures; send and download options; debtors and creditors ageing reconciliation; the Others and Capex saves; the screen configuration edits; fresh first-run company journeys; period and year close defaults.
- **Install and upgrade (0.2.0-beta.4; test mode, no Windows service, existing PostgreSQL 16.4 server, the installer scripts run by hand):**
  - Fresh install: first run, sign-in, one journal voucher posted (HOJR2612-001). Uninstall removing the data through the uninstaller: "Data deleted".
  - Upgrade from the published 0.2.0-beta.3: a backup was taken first, the health check passed, migration 053 was accepted with no checksum error, and the voucher lines were unchanged. The sign-in token from before the upgrade was refused (401), a new sign-in worked. Then uninstall keeping the data, reinstall (health check passed, sign-in and voucher present), and uninstall removing the data: each step passed.
  - Upgrade from the published 0.2.0-beta.2: 15 migrations applied, the voucher lines unchanged, the old sign-in refused and a new one working; uninstall removing the data: "Data deleted".
  - The installer does not print a note about the sign-in change; the note is in this README and the changelog.
  - The 0.1.0 upgrade was tested for the 0.2.0-beta.3 release and was not repeated for this one.
  - The Inno Setup wizard was not run; these runs used `install.ps1` and `uninstall.ps1`.
- **Role switch:** checked through the server only; no screenshot of the switch is included.

**Not run for this release:** the integrity suite part 2, some operations checks, and a full browser run of the journeys listed above under "Not covered".

## Known limitations

- **The configuration and dimension features are new.** Try them on a copy of your data before you make a rule mandatory. A mandatory rule applies to new postings only.
- **The cash flow statement nets an overdrawn cash or bank ledger,** while the balance sheet shows it as a liability.
- **The Journal screen does not apply a configured default narration.**
- **Pay runs now carry the document source `payroll`** (they carried `api` before). A dimension rule that names `api` no longer applies to pay-run vouchers.
- **Vouchers refused before these fixes stay refused.** A voucher posted before this build keeps its earlier refusal at the checker step.
- **The dimension explanation text has a typo** ("it an amount").
- **Not covered by the browser run:** the customer statement; bank reconciliation; TDS on bills; GST return figures; the send and download options; the debtors and creditors ageing reconciliation; the Others and Capex saves; the screen configuration edits; fresh first-run company journeys; period and year close defaults.
- **Integrity part 2 and some operations checks were not re-run** for this release.
- **Foreign-currency invoices and bills cannot be settled.** A receipt or payment against a foreign-currency invoice or bill does not settle it.
- **TDS on a receipt entered as a voucher is not added to the TDS receivable register.**
- **Administrators see all branches.** The branch rules apply to other users.
- **A role switch signs the user out of other devices.**
- **The cash and bank same-day rule is on by default for new installs only.** An upgraded install keeps its own setting.
- **Some report variants are not built.** The Profit & Loss Financial Report shows its heading only (use the Profit & Loss summary, detail or hierarchy views); the credit sales register is empty; some TDS reports under Reports have not been checked (use the TDS screens for TDS figures); a few other report views have not been confirmed to show data.
- **A receipt created by the CFO role can be submitted only by the administrator,** unless that role is given the permission to submit receipts.
- **GSTR-3B table 6.1 shows no payable until challans are recorded,** even when output tax is due.
- **The journal and other entry screens do not offer a ledger whose group is restricted to other voucher types.** The server refuses such a line when it is sent directly.
- **The category master's TYPE column shows some values that do not match their category names** (for example, Customers typed Expense). Check it before you use the Category Analysis reports.
- **Not re-checked in the browser in this release:** bank statement import and matching, payroll upload, GST advance adjustment, the customer and vendor statement figures, and the e-invoice, e-way bill and BRS file downloads.
- **No multi-factor sign-in and no single sign-on.** Sign-in is by user name and password.
- **Not tested:** the Windows service and firewall steps, Linux, and Windows 11. The Windows Setup wizard (an Inno Setup installer) is not part of this beta; use `Install DEASys.cmd` or `install.ps1`.
- **Performance is not proven.** No load test has been run on a large company.
- **Category analysis (CAT) reports need categories set up in Category Master** before you use them.
- **Approvals are by step, not by amount.** Every voucher goes through the same maker, checker and authorizer steps. Approval thresholds are not built.
- **The audit trail is not tamper-evident.**
- **Not included:** Tally XML import, GSTR-7, GSTR-8, GSTR-9C reconciliation, XBRL export, a user-defined report builder, and languages other than English.
- **TDS files are data only.** The 26Q and 27EQ files are CSV data for review. They are not in the return utility (FVU) format, and DEASys does not file TDS returns.
- **Portal answer files use DEASys's own CSV layouts.** They are not the portals' downloads.
- **Connectors are off by default and are not verified with any provider.** No file DEASys produces has been accepted by a portal, an offline utility or a bank. Use the file option until your adviser or bank has accepted a file.
- **DEASys does not file anything for you.** Its tax rates, due dates and file formats are editable defaults that may be out of date or wrong for your case. Check every output with a qualified adviser before you file, pay or sign.

## Support

See [SUPPORT.md](SUPPORT.md).
