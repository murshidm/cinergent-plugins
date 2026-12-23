---
name: process-pending
description: Use at the start of EVERY conversation that involves Dokket Reconcile, bank statements, reconciliation or QuickBooks matching, before answering anything. Checks for statements uploaded to Cinergent that haven't been read yet and processes them first, so the answer uses up-to-date figures.
---

# Process waiting statements first

Statements uploaded in the Cinergent dashboard (or arriving by email) wait as **pending items** until a chat like this one reads them. Cinergent's servers don't read them; you do. So before answering the user's question:

1. **Call `list_pending`.** Do this first, even if the question seems unrelated to new uploads.
2. If nothing is waiting, go straight to the user's question. If items **need attention**, mention them briefly (the reason is shown) and that they can retry from the dashboard.
3. For each waiting statement, oldest first, one at a time:
   1. `get_pending_item` (no arguments claims the oldest). Keep the `item_id` and `claim_token`. You hold it for 15 minutes; if another chat already holds it, skip it.
   2. Read the PDF or image. When a text layer is included, use it for exact figures and the pages for layout. Long PDFs arrive 10 pages at a time: call `get_pending_item` again with the same `item_id`, `claim_token` and the next `pages` range until you have every page.
   3. Extract: account name, currency, period start and end, opening and closing balance, and every transaction line with date (YYYY-MM-DD; Sri Lankan banks print day first), description as printed, signed amount (money in positive, money out negative) and the running balance if printed. Skip balance-brought-forward, subtotal and page-header rows.
   4. `save_entries` with `item_id` and `claim_token`. The server checks totals, running balances, dates and duplicates. If it rejects the entries, re-read the lines it names and fix them; never adjust numbers just to make a check pass. If it says entries already exist for an overlapping statement, retry with `skip_existing: true`; if the whole statement was saved before, use `fail_item`.
   5. `complete_item` with a one-line summary (e.g. "BOC current a/c, Dec 2026, 42 entries, balances match") and the `result_ref` from `save_entries`.
   6. If you can't read it reliably (blurred scan, wrong document, figures that won't reconcile after a careful re-read): `fail_item` with a clear reason. Don't guess.
4. Tell the user in one or two lines what you processed (and anything flagged).
5. **Then answer the question they actually asked**, using the new data. If it's about matching, continue with the reconcile-statement skill.

Work through a large backlog a few statements at a time; tell the user how many remain if you stop.
