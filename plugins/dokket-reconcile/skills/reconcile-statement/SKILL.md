---
name: reconcile-statement
description: Reconcile a bank statement against QuickBooks with the Dokket Reconcile tools. Use when the user wants to match, check or close off a bank statement, or asks what doesn't line up between the bank and the books.
---

# Reconciling a bank statement

Statements, matching and access checks live on Cinergent's servers. Your job is to drive the tools and explain the result. Never invent matches or figures.

## Steps

0. **Pending uploads first.** If you haven't yet in this conversation, follow the process-pending skill (`list_pending` → process → `complete_item`).
1. **Find the statement.** `list_statements`. If the user pasted or attached CSV text in this chat, use `import_statement_csv` (pass account name, currency and the balances if they know them). A PDF or image the user has as a file should be uploaded in the Cinergent dashboard; it then shows up in `list_pending`.
2. **Match.** `reconcile_statement` with the statement id. If it fails with `integration_missing`, tell the user an org admin must connect QuickBooks in the dashboard.
3. **Review.** `get_statement`. Summarise matched, suggested and unmatched in a short table, with totals for money in and money out.
4. **Suggested matches** (same amount, but the date is further apart or there was more than one candidate): list each with both descriptions and ask the user to confirm. Only call `set_line_status` with `matched` after they agree.
5. **Unmatched lines** are the real findings. Group them: bank charges and interest (usually need a journal entry), deposits not in the books, payments not in the books, likely duplicates. Suggest what to record in QuickBooks; Cinergent does not post entries.
6. If the user says a line needs no match (e.g. an internal transfer already handled), `set_line_status` with `ignored` and a short note.

## Notes

- Amounts are in the statement's currency; money in is positive, money out negative.
- `open_lines` lists everything still unmatched or suggested across all statements: the best start for "what's left?".
