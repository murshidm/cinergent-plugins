---
name: dokket-get-started
description: Set up Dokket Reconcile and try it for the first time. Use when the user has just installed or connected it, asks how to get started, what it can do or how to connect it, or when its tools are missing or ask for a sign-in.
---

# Get started with Dokket Reconcile

Take the user from "just installed" to a first matched statement. One step at a time, in plain words; skip what is already done.

1. **Check the connection.** Call `list_pending`.
   - **The tool isn't there, or asks for a sign-in:** the Cinergent connector isn't connected yet. In Claude, open **Customize**, then **Plugins**, open Dokket Reconcile and select **Connect** next to `cinergent-dokket-reconcile`. In Claude Code, run `/mcp`. In ChatGPT or Codex, open the plugin and sign in. On Claude Team or Enterprise an owner has to add the connector for the company first. Then ask the user to come back and try again. Never ask for a password or token in the chat.
   - **It says the organization doesn't have Dokket Reconcile:** pass on the message, which says where an admin can subscribe, and stop.
   - **It answers:** say they're connected and go on.
2. **See what is there.** If files are waiting, follow the dokket-read-files skill now: this is their first result. If nothing is waiting, call `list_statements`.
3. **If they have no statements yet,** offer the two ways to start: attach a bank statement here (PDF, CSV or photo), or upload statements and receipts together in the Cinergent dashboard (https://app.cinergent.io) and come back. If they attach one, read it and save it with `save_entries`, or `import_statement_csv` for CSV text.
4. **Show the result.** Call `open_lines` and say in two or three lines how many bank lines have a receipt, how many suggestions need a look and what is missing.
5. **Suggest what to ask next,** for example:
   - "What's waiting in Dokket Reconcile?"
   - "Which payments still need a receipt?"
   - "Check my latest statement against QuickBooks." This is optional, and needs their own QuickBooks or Xero connector.
