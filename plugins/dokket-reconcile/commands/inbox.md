---
description: Process waiting statements, then show what still needs matching
---

1. Follow the process-pending skill: call `list_pending`, process every waiting statement (`get_pending_item` → `save_entries` → `complete_item`, or `fail_item` with a reason), and report what you processed and anything flagged.
2. Then call `open_lines`. Group the results by statement and show, for each line: date, amount, description and, for suggested lines, the proposed QuickBooks match with its confidence.
3. End with the number of open lines and ask which ones the user wants to work through first.
