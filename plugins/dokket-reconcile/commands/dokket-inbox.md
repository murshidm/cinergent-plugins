---
description: Process waiting statements and receipts, then show what still needs matching
---

1. Follow the dokket-read-files skill: call `list_pending`, process every waiting file (`get_pending_item` → `save_entries` for a statement or `save_document` for each receipt/invoice → `complete_item`, or `fail_item` with a reason), and report what you processed, which receipts matched which bank lines, and anything flagged.
2. Then call `open_lines` (if it says there are more, keep calling it with `after`). Group the results by statement and show, for each line: date, amount, description and, for suggested lines, the proposed receipt or invoice with the reason Cinergent gives.
3. End with the number of lines still without a document and documents still without a bank line, and ask which ones the user wants to work through first.
