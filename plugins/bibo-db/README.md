# BiBo for Claude

BiBo's skills and the BiBo connector for Claude. With them, Claude works
on your company's BiBo books, sales, POS and inventory with your own
BiBo sign-in. It sees only the business units that your roles in BiBo
hold.

- **Reports.** Profit and loss (one period, per business unit, or periods and
  stores side by side), balance sheet, financial health, sales, POS,
  inventory and restocking. Claude names the report and the period for every
  figure and can drill into the entries behind it.
- **Dashboards.** The same reports read together from every angle, and built
  into a dashboard in BiBo's colours when you ask.
- **Ledger and books checks.** The ledger added up by account, sub-account,
  month, store or status, compared with earlier periods, and a books check
  that finds what is wrong and gives the correcting journal lines.
- **Screens.** The records of every BiBo screen you can open: Accounting,
  Sales and the dashboards (Purchase Requests and Inventory among them),
  with their sub-screens.
- **Vouchers and requests as drafts.** Disbursement vouchers, check payments,
  petty cash, journal vouchers and expense requests, also read from photos
  of receipts and bills.
- **Bank reconciliation.** Your bank statement matched with the books, with
  the adjusting entries prepared as drafts.
- **Approvals.** What is waiting for your approval, and approving your own
  step (or rejecting it with your reason, where the screen offers that)
  after you confirm each document, when your company allows it, purchase
  requests included. As with Approve on the screen, the last approval step
  posts a voucher, or hands a purchase request to Accounting; where its
  business unit turns on automatic processing, BiBo then makes its
  voucher, which waits for its own approval.
- **Roles and access.** What your roles open, and why a screen is not
  available. A super admin or user role administrator can ask the same about
  other people. Claude only answers; it never gives or removes a role.
- **Print and download.** Any report as PDF, Excel or CSV.

Claude saves, approves or rejects only after you say yes in the
conversation, and only when your company allows it. Claude never voids, cancels or deletes a
record, never approves a document you prepared, and discards a draft only
when you ask. What saving and approving do is set out under
[What this plugin runs and sends](#what-this-plugin-runs-and-sends).

## Before you start

1. Your company is on BiBo's shared server (you sign in to BiBo with
   your company code).
2. A super admin has turned Claude on for your company in BiBo › Claude.
3. You hold the AI-CLAUDE-CONNECTOR function in BiBo, or you are a super
   admin.

## Install

**Claude (web, desktop and Cowork).** Once BiBo is listed in Claude's
directory, search for BiBo under Connectors or Plugins. You can also choose
Plugins in the sidebar, then Add › Add marketplace › Add from a repository.
Enter `natsu3173/bibo-claude-plugin` in URL, leave **Sync automatically** on so that each new
version reaches you, and choose **Sync**. Then:

1. In Plugins, choose the **Skills** tab and search for **BiBo**. Open
   the one that says **Connector & skills · By you**, and choose **Add**. A
   BiBo marked **Community** is the connector without the skills.
2. On its page, under Connectors, choose **Connect**. The **Add custom
   connector** window is filled in already: change nothing and choose **Add**.
3. Approve on BiBo's page, as described below.

**Claude Code.**

```
/plugin marketplace add natsu3173/bibo-claude-plugin
/plugin install bibo-db@bibo
```

The plugin adds the BiBo connector, `https://biboadmin.com/api/mcp.php`. The first time Claude
uses BiBo, it opens BiBo's approval page. Sign in with your company
code and your own account, check the company and account it names, enter
your BiBo password and approve (or, where your company signs in with
Google, approve with Continue with Google). Claude now works as you, in
that company. To sign out, or to switch to another company or person, ask Claude "sign me
out of BiBo" (skill `bibo-db-switch-account`).

**Company on its own BiBo server.** If your company does not sign in on the
shared server yet, the connector address is your company's own. Copy it from
BiBo › Claude and add it in Claude › Settings › Connectors › Add custom
connector. The skills work with either address.

## Skills

- `bibo-db-accounting`: Use for BiBo accounting analysis.
- `bibo-db-approvals`: Use when the person asks about approvals in BiBo.
- `bibo-db-bank-recon`: Use when the person wants a bank account reconciled in BiBo.
- `bibo-db-books-check`: Use when the person wants the BiBo books checked.
- `bibo-db-dashboard`: Use when the person wants their BiBo figures analysed from every angle or turned into a dashboard.
- `bibo-db-inventory`: Use for BiBo inventory questions.
- `bibo-db-print-export`: Use when the person wants an BiBo report printed, saved as PDF or downloaded as Excel or CSV.
- `bibo-db-reports`: Use when the person asks about figures in BiBo.
- `bibo-db-roles-access`: Use when the person asks who can use what in BiBo, or why something is not available.
- `bibo-db-sales`: Use for BiBo sales and POS questions.
- `bibo-db-scan-to-entry`: Use when the person shares photos, scans or PDFs of receipts, official receipts, sales invoices, supplier bills or other documents and wants them entered in BiBo.
- `bibo-db-screens`: Use when the person asks what an BiBo screen lists or a dashboard shows.
- `bibo-db-switch-account`: Use when the person wants to sign out of BiBo, or to work as another company or another person.
- `bibo-db-vouchers`: Use when the person wants BiBo accounting records prepared.

## What this plugin runs and sends

- The plugin is made of instructions (the `skills` folder) and the address of
  the BiBo connector (`.mcp.json`): `https://biboadmin.com/api/mcp.php`. It runs no program on
  your computer and stores nothing there. Through that address, Claude sends
  your requests to BiBo's server and gets the answers back.
- Everything goes through the BiBo connector, with your sign-in. Each call
  is checked against your roles and business units and is written to your
  company's activity log in BiBo › Claude.
- Customer contact details are never returned: e-mail addresses and phone
  numbers are also left out of the text of records. In sales figures and
  screens, cashiers and staff are shown under pseudonyms; a document waiting
  for your approval shows who it is for, such as the employee asking for
  leave. Questions about other people's roles are answered only for a super
  admin or a user role administrator, with names and no contact details.
- Records are prepared as drafts first, and drafts are kept in your
  company's BiBo database. A draft is saved only when you press Save in
  BiBo, or when you confirm in Claude and your company allows saving from
  Claude. Pressing Save in BiBo saves it as the screen does (approved at
  once if you hold AUTO-APPROVE). Saved from Claude, vouchers and requests
  wait for approval, and a check payment is recorded and posted at once
  against its posted voucher. Saving sends BiBo's usual approval e-mails.
- Approving from Claude, when your company allows it, works like Approve on
  BiBo's screen: you approve your own step (or reject it with your reason,
  where the screen offers that) after you confirm each document. A voucher
  is posted when yours is its last approval step; a purchase request then
  goes to Accounting, where BiBo may make its voucher, which waits for
  its own approval. Claude never decides a document you prepared.
- Voiding, cancelling and deleting records stay on BiBo's screens.
- When your company turns on Documents from Claude, the PDF reports and
  slides Claude makes are kept in BiBo › Claude › Documents, and the
  report results Claude receives are kept for two days so that a document
  can quote them.

## Updates

New versions are listed in [CHANGELOG.md](https://github.com/natsu3173/bibo-claude-plugin/blob/main/CHANGELOG.md).
Plugins from the Claude directory update on their own. In Claude Code, turn
on auto-update for the bibo marketplace under `/plugin` ›
Marketplaces, or run `/plugin marketplace update bibo`.

## Privacy

See the [privacy policy](https://github.com/natsu3173/bibo-claude-plugin/blob/main/PRIVACY.md).

## Support

E-mail customersupport@biboadmin.com or visit https://biboph.app.

BIBO TECHNOLOGIES CORP
