# Privacy policy: BiBo for Claude

Last updated: December 23, 2026

This policy covers the BiBo connector for Claude and the BiBo plugin for
Claude (`bibo-db`, with the `bibo-db-*` skills). Both are provided by
BIBO TECHNOLOGIES CORP ("we", "us"). Your company's use of BiBo itself is covered by
the BiBo User Agreement and Privacy Notice.

## What the plugin does on your device

The plugin is made of written instructions (skills) and the address of the
BiBo connector (`https://biboadmin.com/api/mcp.php`). It runs no program on your device and
stores nothing there. Through that address, Claude sends your requests to
BiBo's server and receives the answers; the connector, below, is what
reads, prepares, stores and logs.

## What the connector does

- It works only after a person in a company that uses BiBo, signed in to
  BiBo, approves the connection and confirms it with their BiBo
  password or, where their company signs in with Google, their Google
  account. Claude then works as that person, in that company.
- It works only while a super admin of that company has switched Claude on,
  and only for people who hold the AI-CLAUDE-CONNECTOR function or are super
  admins.
- It reads only what that person may open in BiBo: the business units
  their roles hold and the screens their functions open. It returns results
  to Claude for the conversation in which the person asked for them.
- Customer contact details (such as phone numbers, e-mail addresses and
  addresses) are never returned, and e-mail addresses and phone numbers are
  left out of the text of records. In sales figures and screens, cashiers
  and staff are shown under pseudonyms; a document waiting for the person's
  approval shows who it is for (for example the employee asking for leave).
- It answers questions about roles and access: which screens a person may
  open, their roles, business units and approver steps. Everyone may ask
  about themselves. Only a super admin or a user role administrator, who
  sees the same in BiBo, may ask about other people, who are then shown
  by name, account ID and account status, without contact details. It never
  gives or removes a role.
- It reads, and prepares records as drafts only while the company allows
  it. It saves a record or approves a document only when the company has
  turned that on, the person holds the BiBo function for it, and the
  person confirmed it. Saved from Claude, vouchers and requests wait for
  approval, and a check payment is recorded and posted at once against its
  posted voucher; saving sends BiBo's usual approval e-mails. Approving
  (or rejecting with the person's reason, where the screen offers it) works
  like the screen's own button: a voucher is posted when the person's
  approval is its last step, and a purchase request then goes to
  Accounting, where BiBo may make its voucher, which waits for its own
  approval. It never voids, cancels or deletes a record, and never
  decides a document the person prepared. Prepared drafts are
  kept in the company's own BiBo database; a draft is discarded only
  when the person asks, and stays there marked discarded.
- Pictures and PDFs of receipts or bills that the person shares are read by
  Claude. The connector receives only the values Claude read from them, not
  the files.

## What we store

- **The connection:** who approved it, for which company, what it may do, and
  when. Access tokens last one hour and are renewed for at most 30 days. A
  connection ends after 90 days at the latest, and at once when the person
  changes their password, is made inactive, or the connection is ended in
  BiBo › Claude or from Claude.
- **The activity log:** every call made through the connector, with the
  person, the connection, the tool, the outcome and the IP address it came
  from. The person can read their own activity, and the company's super
  admins can read all of it, in BiBo › Claude. It is deleted after 180
  days unless the company keeps it longer.
- **Prepared drafts:** the records Claude prepares, with the values it read
  from pictures, and whether each was saved or discarded. They stay with
  your company's other BiBo records.
- **Documents from Claude:** only while the company has turned this on.
  The PDF reports and PowerPoint decks Claude makes are kept in BiBo ›
  Claude › Documents (the file, its title, its business units and who made
  it) until the person who made one, or a super admin, deletes it there.
  The person who made a document, the company's super admins, and people who
  may open BiBo › Claude and hold every business unit it covers can open
  it. While this is on, the report results Claude receives are also kept
  for two days, for the person who ran them, so that a document can quote
  them.
- **Downloads:** a report asked for as PDF, Excel or CSV is not stored. The
  file is made when its download link is opened; the link works for 15
  minutes and only while the connection is active.

These are kept in your company's BiBo database with your other BiBo
records (document files on BiBo's server, sent only to signed-in people
who may open them), until your company clears them or closes its account,
except where a shorter time is given above.

We do not receive or store your Claude conversations. The connector receives
only the requests Claude makes to it.

## Anthropic

Results returned by the connector become part of your conversation with
Claude, which is provided by Anthropic. Anthropic handles them under its own
terms and privacy policy and your Claude account settings.

## Sharing

We do not sell the data the connector handles, and we do not use it for
advertising. We share it only with the service providers that host and run
BiBo for us, or when the law requires it.

## Your rights

Under the Data Privacy Act of 2012 (Republic Act No. 10173), you may ask to
see, correct or delete personal data about you. Ask your company's BiBo
administrator first, since your company controls its records, or contact us.

## Contact

BIBO TECHNOLOGIES CORP, customersupport@biboadmin.com, https://biboph.app
