# Changelog

Every version of the BiBo plugin for Claude (`bibo-db`). Claude installs a new
version when `version` in the plugin's `.claude-plugin/plugin.json` changes.
Changes to the BiBo connector itself (new reports, record kinds or rules)
reach Claude as soon as the server is updated, without reinstalling. They are
listed under the release that follows them.

## 1.4.3 (2026-12-26)

- Updated skill: `bibo-db-inventory`.
- The BiBo connector changed in Screens and dashboards and Connection, sign-in
  and limits. Claude gets these changes from the server, without reinstalling.
- `bibo-db-inventory` follows the connector's new stock reports: they read
  BiBo's Inventory from the day the company began using it, and the earlier
  stock ledger for periods that ended before. Claude says which one was read,
  and warns when stores have no stock counted yet.

## 1.4.2 (2026-12-24)

- Updated skills: `bibo-db-dashboard`, `bibo-db-inventory`, `bibo-db-reports`
  and `bibo-db-screens`.
- The BiBo connector changed in Documents (PDF and slides), Screens and
  dashboards and Connection, sign-in and limits. Claude gets these changes
  from the server, without reinstalling.
- `bibo-db-inventory` now starts from BiBo's Inventory screen: today's store
  orders and what a commissary has to make, late deliveries, goods to receive,
  returns, documents, movement, restocking and billing, besides stock, reorder
  and equipment. It uses the views your connection offers; the new ones answer
  once BiBo's server has the connector update.
- Dashboards use BiBo's orange instead of the former green.

## 1.4.1 (2026-12-23)

- Updated the plugin's README.
- The BiBo connector changed in Documents (PDF and slides) and Connection,
  sign-in and limits. Claude gets these changes from the server, without
  reinstalling.

## 1.4.0 (2026-12-23)

- New skill `bibo-db-roles-access`: use when the person asks who can use what
  in BiBo, or why something is not available.
- Updated the plugin's README.
- The BiBo connector changed in Approvals, Bank reconciliation, Documents (PDF
  and slides), Prepared records, Reports, Roles and access, Screens and
  dashboards and Connection, sign-in and limits. Claude gets these changes
  from the server, without reinstalling.
- Bank reconciliation from Claude now needs the ACCTG-ADMIN role, as the
  Accounting page does.

## 1.3.0 (2026-12-22)

- Updated skills: `bibo-db-accounting`, `bibo-db-approvals`,
  `bibo-db-bank-recon`, `bibo-db-books-check`, `bibo-db-dashboard`,
  `bibo-db-inventory`, `bibo-db-print-export`, `bibo-db-reports`,
  `bibo-db-sales`, `bibo-db-scan-to-entry`, `bibo-db-screens`,
  `bibo-db-switch-account` and `bibo-db-vouchers`.
- Removed skill: `bibo-db-inventory-requests`.
- Updated the plugin's description and links and the plugin's README.
- The BiBo connector changed in Approvals, Prepared records, Screens and
  dashboards and Connection, sign-in and limits. Claude gets these changes
  from the server, without reinstalling.

## 1.2.3 (2026-12-22)

- Updated skills: `bibo-db-accounting`, `bibo-db-approvals`,
  `bibo-db-bank-recon`, `bibo-db-books-check`, `bibo-db-dashboard`,
  `bibo-db-inventory`, `bibo-db-inventory-requests`, `bibo-db-print-export`,
  `bibo-db-reports`, `bibo-db-sales`, `bibo-db-scan-to-entry`,
  `bibo-db-screens`, `bibo-db-switch-account` and `bibo-db-vouchers`.
- Updated the plugin's description and links and the plugin's README.
- The BiBo connector changed in Approvals, Bank reconciliation, Prepared
  records and Connection, sign-in and limits. Claude gets these changes from
  the server, without reinstalling.
- Every text now says exactly what saving does: saved from Claude, vouchers
  and requests wait for approval, a check payment is posted at once and a
  transfer is created already approved; pressing Save in BiBo saves as the
  screen does (approved at once for someone who holds AUTO-APPROVE); saving
  sends BiBo's usual approval e-mails.
- Approving from Claude can also reject, with the person's reason, where the
  screen offers it; texts and the approval page now say so.
- Connector: e-mail addresses and phone numbers are left out of the text the
  approval tools return; save_prepared_records and approve_documents are
  marked open-world (they send BiBo's e-mails); the bank reconciliation and
  adjustment texts say what is kept (two-day results, drafts); Claude asks
  before discarding rows with problems.

## 1.2.2 (2026-12-21)

- Updated skills: `bibo-db-accounting`, `bibo-db-approvals`,
  `bibo-db-bank-recon`, `bibo-db-books-check`, `bibo-db-dashboard`,
  `bibo-db-inventory`, `bibo-db-inventory-requests`, `bibo-db-print-export`,
  `bibo-db-reports`, `bibo-db-sales`, `bibo-db-scan-to-entry`,
  `bibo-db-screens`, `bibo-db-switch-account` and `bibo-db-vouchers`.
- Updated the plugin's README.
- Drafts are discarded only when the person asks or agrees; a discarded draft
  stays marked discarded and saved records are never touched.
- Privacy policy and README: through the connector address Claude sends the
  person's requests to BiBo's server, which reads, prepares, stores and logs
  as described; the plugin itself stores nothing on the device.

## 1.2.1 (2026-12-21)

- Updated skills: `bibo-db-accounting`, `bibo-db-approvals`,
  `bibo-db-bank-recon`, `bibo-db-books-check`, `bibo-db-dashboard`,
  `bibo-db-inventory`, `bibo-db-inventory-requests`, `bibo-db-print-export`,
  `bibo-db-reports`, `bibo-db-sales`, `bibo-db-scan-to-entry`,
  `bibo-db-screens`, `bibo-db-switch-account` and `bibo-db-vouchers`.
- Updated the plugin's description and links, the license and the plugin's
  README.
- The BiBo connector changed in Prepared records and Connection, sign-in and
  limits. Claude gets these changes from the server, without reinstalling.
- Listing, README, privacy policy, skills and the connector's tool texts
  corrected to say what saving and approving really do: saving works as on
  BiBo's screens (vouchers and requests wait for approval, a check payment is
  posted against its posted voucher, a transfer is ready for delivery), and
  approving the last step posts the document. Nothing is voided, cancelled or
  deleted from Claude.
- Privacy policy: prepared drafts, documents from Claude and the two-day
  report results are now listed under what is stored. The provider is BIBO
  TECHNOLOGIES CORP.

## 1.2.0 (2026-12-21)

- Published on GitHub (`natsu3173/bibo-claude-plugin`) as a Claude
  marketplace, `bibo`, ready for Claude's directory.
- The plugin from GitHub and from the directory brings the BiBo connector
  (`.mcp.json`): `https://biboadmin.com/api/mcp.php`, the shared server's one
  address for every company in the registry. Installing it adds the
  connector; the first use opens BiBo's approval page. The download in BiBo
  › Claude still carries no connector, for companies on their own server.
- `bibo-db-switch-account` and the shared rules now tell the two kinds of
  server apart: on the shared server, switching company is sign out, sign in
  to the other company and reconnect, with the same address.
- The plugin icon is the square 512 px app icon.
- The connector: every tool also carries its title in its annotations, and
  `save_prepared_records` and `approve_documents` are marked as changing
  data (`destructiveHint`), so Claude may ask before each save or approval.
  The confirmation they already required stays as it was.

## 1.1.0 (2026-12-19)

- New skills:
  - `bibo-db-vouchers`: disbursement vouchers, check payments, petty cash
    vouchers, journal vouchers and expense requests prepared as drafts,
    checked as BiBo's screens check them.
  - `bibo-db-scan-to-entry`: receipts, invoices and bills from photos, scans
    or PDFs prepared as vouchers, petty cash, expense requests or journal
    vouchers.
  - `bibo-db-inventory-requests`: spoilage, consumption and transfer
    requests from the screens' own item catalogs.
  - `bibo-db-approvals`: documents waiting for the person's approval
    (vouchers, petty cash, journal vouchers, fixed assets, counts, expense
    requests, and the spoilage, consumption, production plan, purchase
    request and order, overtime and leave screens), their lines and steps,
    and approving (or rejecting with a reason where the screen offers it)
    after a yes.
  - `bibo-db-screens`: the records of every BiBo screen the person can open
    (Accounting, Sales, Inventory and the dashboards with their sub-screens).
  - `bibo-db-print-export`: reports as PDF, Excel or CSV by a short-lived
    download link.
  - `bibo-db-bank-recon`: a bank statement reconciled with the account's
    posted entries (matches, outstanding checks, deposits in transit, the
    reconciliation statement), and journal voucher drafts for the adjusting
    entries the person agrees to.
- The connector (no reinstall needed for these): records prepared as drafts
  while the company's Drafts from Claude setting is on (the default); saving
  them with Save in BiBo, or from Claude after a yes, only with Saving from
  Claude on and the AI-CLAUDE-SAVE function (saved as described in 1.2.3);
  approving from Claude only with Approvals from Claude on and the new
  AI-CLAUDE-APPROVE function. Nothing is voided or deleted from Claude.
- Database: `database/migrations/2026-12-19_bibo_db_claude_drafts.sql`.

## 1.0.0 (2026-12-15)

- First release, packed as `public/downloads/bibo-db.plugin`.
- Skills (BiBo's `bibo_db_` naming, written `bibo-db-` because Claude allows
  only lowercase letters, digits and hyphens in skill names):
  - `bibo-db-reports`: profit and loss, comparative P&L, balance sheet,
    financial health, sales, POS, inventory and restocking, with drill-down.
  - `bibo-db-dashboard`: the same reports read together from every angle,
    and dashboards in BiBo's colours.
  - `bibo-db-accounting`: the ledger added up and compared by period, and the
    books check.
  - `bibo-db-books-check`: what is wrong in the books, with correcting
    journal lines for a person to enter.
  - `bibo-db-inventory`: stock on hand, value, cover and the restocking plan.
  - `bibo-db-sales`: sales report, sales analysis and POS reports.
  - `bibo-db-switch-account`: sign out, or switch company or person.
- This first version only read: 1.0.0 saved, posted and approved nothing
  from Claude (saving and approving came in 1.1.0).
- No `.mcp.json`: each BiBo company has its own connector address
  (`<company API address>/api/mcp.php`), added once in Claude › Settings ›
  Connectors.
