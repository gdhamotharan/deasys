# Changelog

## v0.2.0-beta.4 (beta, not yet released as a final version)

This is a beta for evaluation and trial use. It is not complete, not certified and not compliant with any statutory requirement.
The feature coverage figures are in [docs/FEATURES.md](docs/FEATURES.md). The test results are in the README, under "What has been tested".

**Before you upgrade or install:** PostgreSQL 16 is recommended (13 or later is accepted). Read [INSTALL.md](INSTALL.md) first. Upgrading from 0.2.0-beta.3, 0.2.0-beta.2, 0.2.0-beta.1 or 0.1.0 keeps the data; a backup is taken first. An install from 0.2.0-beta.3 upgrades cleanly.

**Sign-ins end once on upgrade.** The sign-in token now carries new issuer and audience names, so every user signs in again after the first start of this version. No data is changed.

### Changed

- The sign-in token issuer and audience are now `deasys-api` and `deasys-clients`.

## v0.2.0-beta.3 (beta, not yet released as a final version)

This is a beta for evaluation and trial use. It is not complete, not certified and not compliant with any statutory requirement.
The feature coverage figures are in [docs/FEATURES.md](docs/FEATURES.md). The test results are in the README, under "What has been tested".

**Before you upgrade or install:** PostgreSQL 16 is recommended (13 or later is accepted). Read [INSTALL.md](INSTALL.md) first. Upgrading from 0.2.0-beta.2, 0.2.0-beta.1 or 0.1.0 keeps the data; a backup is taken first. Migrations 047 to 062 run on upgrade.

**Try the new configuration and dimension features on a copy of your data before you make a rule mandatory.**

### Added

- **Configuration-driven voucher entry.** The fields shown, required, read-only or defaulted on each voucher type, by role and by branch, are set on the Voucher configuration screen (migrations 047 to 051).
- **Financial dimensions.** Cost centre, profit centre, department, employee and other dimensions, with rules that make each one optional, mandatory, hidden or forbidden for a voucher type, ledger, ledger group, direction, branch, role or amount. The rules are stored in the database and enforced by the server on every posting path (migrations 053 to 056). The Dimension rules screen has a tester that shows which rules apply to a line and why.
- **Dimension fields on lines.** Voucher, invoice, bill, credit and debit note and recurring template lines show the dimension fields under each line, with a mandatory marker; a note shows the values a credit or debit note inherits (migration 059).
- **Reports by dimension.** The trial balance and the ledger transactions can be grouped by a dimension value (for example by profit centre or cost centre).
- **Screen configuration and defaults.** The Screen configuration screen sets, per screen, role and branch, which fields are shown, required, read-only, labelled or defaulted, with the rule that fills a default (migrations 057 and 058). Defaults are applied to new documents; a field can remember the last value used.
- **Per-user defaults.** A user can make a value of a screen their own default (for example a pay mode), and reset it from the account page.
- **Fixed-asset category rules and ledger defaults.** A fixed-asset category supplies its useful life and depreciation method on acquisition; the ledger master supplies the state and GST number of a new ledger (migration 060).
- **TDS defaults.** A vendor's default TDS section and deductee type come from its TDS deductee profile; the branch's TDS deductor is used on a purchase bill (migration 061).
- **Module switcher.** The left menu has one button that opens a full-width list of the modules; the three-column grid is removed.
- **Document source on pay runs.** A pay run is now recorded with the document source `payroll` (it was `api`).

### Changed

- **System postings are marked.** A system posting with no line entry (bank statement, pay run, fixed-asset journal, invoice settlement or advance) is marked on its document source, so the dimension checks know it has no line entry surface (migration 062).
- **Balance sheet views classify by balance sign.** The summary, detail and multi-column views place each ledger by the sign of its closing balance, so a debit on a liability ledger shows as an asset and a credit on an asset ledger as a liability.
- **Dimension checks read the single cost centre of an unsplit line.** A line with one cost centre satisfies a cost-centre rule; before, only an allocation did.
- **Cost-centre report reads the line.** The cost-centre dimension report shows lines carrying a single cost centre instead of listing them as "(none)".

### Fixed

- **System postings are never refused by a dimension rule that cannot be satisfied.** A bank statement voucher, a payroll pay run, a fixed-asset journal (acquisition, depreciation, disposal), a year-close journal, a forex revaluation, an interest journal and a GST advance receipt or adjustment have no line entry on the screen; a mandatory profit-centre rule used to refuse them ("Profit centre is required on line 1"). They pass the maker, checker and authoriser steps now.
- **Bank reconciliation counts posted vouchers only.** The book balance and the cleared and uncleared lists count posted vouchers only, as the trial balance does (carried from 0.2.0-beta.2 and rechecked here).
- **Vouchers refused before these fixes stay refused.** A voucher posted before this build keeps its earlier refusal at the checker step; only new postings take the fix.

### Not in this release

- Foreign-currency invoices and bills cannot be settled.
- TDS on a receipt entered as a voucher is not added to the TDS receivable register.
- Administrators see all branches.
- A role switch signs the user out of other devices.
- The Journal screen does not apply a configured default narration.
- The cash flow statement nets an overdrawn cash or bank ledger, while the balance sheet shows it as a liability.
- The dimension explanation text in the tester has a typo ("it an amount").
- Multi-factor sign-in and single sign-on are not built.

## v0.2.0-beta.2 (beta, not yet released as a final version)

This is a beta for evaluation and trial use. It is not complete, not certified and not compliant with any statutory requirement.
The feature coverage figures are in [docs/FEATURES.md](docs/FEATURES.md). The test results are in the README, under "What has been tested".

**Before you upgrade or install:** PostgreSQL 16 is recommended (13 or later is accepted). Read [INSTALL.md](INSTALL.md) first. Upgrading from 0.2.0-beta.1 or 0.1.0 keeps the data; a backup is taken first.

### Added and changed

- **Access period on vouchers.** A voucher date outside a user's access period is refused, with the period named in the message.
- **Same-day cash and bank rule.** The same-day rule for cash and bank vouchers. It is on by default for new installs only; an upgraded install keeps its own setting.
- **Ledger day freeze.** A day can be frozen for a ledger, so that vouchers dated on it are refused for that ledger.
- **Manual reversal.** An authorised voucher can be reversed by hand (permission `voucher.reverse`). The reversal is a draft with every line turned round and goes through the maker, checker and authorizer steps.
- **Inter-branch balancing.** A voucher that spans branches is balanced by lines the server posts to each company's inter-branch ledger.
- **Voucher-type rules per group.** A group can be limited to the voucher types it may use.
- **Others voucher type.** The menu and the chooser use the Journal permission, as the server does.
- **Role and branch switch.** A user with more than one role or branch mapping can switch to another one without signing in again. The switch signs the user out of other devices.
- **Optional sign-in network list.** Sign-in can be limited to listed addresses or CIDR blocks (off by default). Users with the network bypass sign in from any address.
- **My Task status list.** My Task lists the vouchers in the status you choose, for the statuses your permissions allow. The earlier status list view is still available.
- **Category master.** Ledger categories are maintained on their own screen, with their type and group. The Category Analysis reports read them.
- **Reports.** Many reports are built or fixed, including the trial balance, profit and loss, balance sheet and debtors ageing. The balance sheet views (summary, detail and multi-column) agree with the trial balance: a debit balance on a liability ledger is shown as an asset, and a credit balance on an asset ledger as a liability.
- **Settlement of receipts entered as vouchers.** A receipt entered as a voucher settles the invoice it is allocated to, and the invoice shows as paid.
- **Unique voucher numbers.** A voucher number cannot be used twice in a branch and voucher type.
- **Server-side checks.** The rules above are checked by the server, so a request that breaks one is refused whichever screen sends it.

### Fixed

- **Bank reconciliation counts posted vouchers only.** The book balance, the opening and the cleared and uncleared lists used to include draft vouchers; they now include only posted (authorised) vouchers, as the trial balance does.
- **Schedule III follows the balance-sheet rule.** A credit balance on an asset ledger is shown as a liability, and an input tax ledger and an output tax ledger in the duties group are no longer netted against each other.
- **TDS remittance reports find the TDS payable ledgers.** They read the payable ledgers from the TDS configuration; the old ledger flag is used only when no company has mapped one.
- Approving a note authorises its voucher.
- The bank auto-match and reconciliation screens, the NEFT file and the Schedule III depreciation line.
- Ledger names are stored trimmed, with internal spaces collapsed; a duplicate name is refused.
- The audit log is readable only by the roles that may see it.

### Not in this release

- Foreign-currency invoices and bills cannot be settled.
- TDS on a receipt entered as a voucher is not added to the TDS receivable register.
- Administrators see all branches.
- Multi-factor sign-in and single sign-on are not built.

## v0.2.0-beta.1 (beta, not yet released as a final version)

This is a beta for evaluation and trial use. It is not complete, not certified and not compliant with any statutory requirement.
The feature coverage figures are in [docs/FEATURES.md](docs/FEATURES.md).

**Before you upgrade or install:** PostgreSQL 13 or later is now a prerequisite. The installer no longer installs a database.
Read [INSTALL.md](INSTALL.md) first.

### Changed behaviour

- **PostgreSQL is a prerequisite.** Install PostgreSQL 16 or later (13 is the minimum). The installer asks for the connection, tests it, and writes nothing until the test works. Earlier installs that used the bundled database keep that database.
- **Installer.** The installer shows the terms, asks for the database connection (host, port, database, login and a hidden password), and runs its checks before it changes anything. An unattended install takes the same answers from `DEASYS_DB_*` variables.
- **Sign-in sessions.** A sign-in token lasts 60 minutes. A session ends on sign-out, a password change, a deactivation, or a change of a user's default role or branch.
- **Sign-in throttle.** Failed sign-in attempts are counted before the password is checked, so parallel guesses cannot exceed the limit.
- **Optional voucher rules are off by default.** Rules that a voucher must satisfy (for example, payment details) are opt-in settings. They stay off until an administrator turns them on.
- **Default roles.** A new installation gets role templates for each job: Administrator, CFO, Senior Accountant, Junior Accountant, Checker, Authorizer, Auditor and Viewer. The Auditor role creates and changes nothing. Every route is default-deny: a user needs the permission the route names. See [the guide, section 6.6](USER-GUIDE.md#66-roles-and-permissions).
- **Opening-balance difference.** While the opening balances of the ledgers do not agree, the trial balance, the Schedule III balance sheet and the close checklist show a line "Difference in opening balances". It clears when the openings agree. One-sided openings are still accepted.
- **Connectors are off by default.** Each external connector (GST return, e-invoice, e-way bill, GSTR-2B, Form 26AS, bank payment, bank statement) must be switched on by an administrator and given its settings. None has been verified with any provider.
- **The first-start message.** Starting the program with no database configured prints the steps to create the database and the connection string.

### Added

- **Portal answer files** (`/gst/portal-responses`): upload the e-invoice IRN result, the e-way bill result, the GST return acknowledgement (ARN and date) and the TDS challan CIN as CSV. Each file is checked row by row; rows that fail the checks are listed with their line numbers and the others are applied. These are DEASys's own CSV layouts, not the portals' downloads.
- **Bank response** (`/bank-response`): upload the bank's status file for NEFT payments, with the column and status mapping. Lines that are not applied are listed.
- **GSTR-9 working data** (`/gst/gstr9`): the annual working data as JSON and as one CSV. This is not the portal's offline file.
- **Connector framework** (off by default): test connection, send, cancel and fetch for each connector, with a request log that holds no secrets. Secrets are sealed in the database and never shown again.
- **E-mail of invoices**: the invoice PDF attached, sent through an SMTP server you configure (STARTTLS or TLS; sign-in only on an encrypted connection). Off until configured.
- **Statement and reminder PDFs** on the customer and vendor screens. Plain layout, not mailed.
- **Form 26AS** import also reads the portal's `^`-delimited text layout.
- **Bank statement rules** can be tested against a statement before they are saved; nothing is saved by the test.
- **Payroll file upload** on the integration screens, for the payroll interface (the interface reads a file; DEASys does not compute payroll).

### Fixed

- Parallel requests that create the same ledger name create one ledger, whatever the letter case.
- Data Entry and other roles no longer read the audit trail, the API keys or the webhooks.
- Bank file screens show only the branches the user may see.
- Statement and reminder requests return the rule's own message (for example, a reminder with no overdue invoices) rather than a server error.
- A receipt or payment entered as a voucher against an invoice or bill now settles it.
- The Profit & Loss and Balance Sheet views show their amounts, including the expense side and the profit or loss.
- Debtors Ageing lists the open invoices of customers who owe money.

### Verified

- Server tests (`go test ./...`) on a seeded database: every package passes except two tests with out-of-date expectations (see the README).
- Browser: a receipt and a payment, each entered as a voucher and checked and authorised by separate users, settle a sales invoice and a purchase bill. The trial balance, profit and loss, balance sheet and debtors ageing agree with the postings.
- Fresh install in test mode (no service, no firewall rule) against PostgreSQL 13.6: first run, sign-in, and one voucher posted through maker, checker and authoriser.
- Upgrade in place from 0.1.0 (test mode, PostgreSQL 13.6): the database is backed up first, 27 scripts are applied, and the data, sign-in and balances are unchanged.
- Uninstall with the data kept, and uninstall with the data removed.

### Not verified or not built in this beta

See the known limitations in [the README](README.md#known-limitations).

## v0.1.0 (first public release)

First public release of DEASys: the accounting server with its web interface, for Windows and Linux.

- Installation: Windows installer with bundled PostgreSQL 16 or an existing server; zip with install.ps1; uninstall keeps data unless asked; upgrade backs up first and rolls back on failure.
- First run: six-step first-run wizard in the browser (organisation, first branch, administrator, financial year and currency, review); `init-admin` as a command-line alternative.
- Accounts: double-entry vouchers (journal, payment, receipt, contra, capex, audit, MEE, sales, purchase, credit note, debit note) with maker, checker and authorizer steps and reasons on reject.
- Sales invoices and purchase bills: draft, submit, check, approve, post to ledger, mark as sent, cancel; print view and PDF; attachments (no virus scan).
- Customers and vendors: statements, debtor and creditor ageing, overdue reminders, recurring invoices, GST profile.
- Receipts, payments and credit and debit notes settled against invoices (notes and receipts take a second approval round).
- GST: GSTIN registrations, state codes, tax ledger mapping, HSN and SAC rates, tax on invoices with the GST preview; ITC ledgers, reversals, payment challans and non-payment exceptions; returns data with tie-out, freeze and filed status; filing calendar; late fee and interest calculators; GSTIN check; GSTR-2A and 2B reconciliation; e-invoice and e-way bill payloads with results recorded from an external connector.
- TDS and TCS: rates, parameters, deductor, deductee profiles; deductions on payment vouchers; challans; return data for review; certificates (HTML view); TDS by section; exceptions. Not filing files.
- Cost categories, cost centres, budgets, credit and budget controls.
- Multiple currencies, exchange rates, forex revaluation, interest settings and statement.
- Cheque books, cheque assignment and printing, post-dated cheques.
- Bank upload, bank process, bank reconciliation (BRS), NEFT bank file.
- Reports: financial statements, registers, ageing, cost and budget reports; export to CSV and Excel and print view (HTML and PDF); drill-down; saved reports.
- Day close and year-end close; carry-forward.
- Roles and permissions per screen and action; users; numbering series; audit log (read only).
- Integrations: API keys with scopes and branch limits; inbox; invoice, voucher and TDS imports; masters reads; signed webhooks; screens under Administration.
- Command-line tools: init-admin, migrate, backup, restore, set-password, config, service (Windows).
