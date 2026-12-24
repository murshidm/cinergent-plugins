# Dokket Reconcile

Match bank statements to receipts, invoices and bills from Claude, ChatGPT or Codex. Checking the result against your books (QuickBooks, Xero or another system) is an optional last step.

1. Install the plugin (see https://app.cinergent.io/plugins/dokket-reconcile). In ChatGPT, add Cinergent as a custom MCP server instead (Plugins → + → Add custom MCP server, with the URL shown on that page).
2. Upload bank statements and receipts/invoices together (PDF, CSV or photos) in the Cinergent dashboard. They wait there as pending items.
3. In Claude, ChatGPT or Codex, ask anything about them (or run `/inbox` in Claude). On first use, sign in to Cinergent; your organization must have Dokket Reconcile.

Your own Claude, ChatGPT or Codex reads the files: the plugin first processes anything waiting and saves statement lines and documents (Cinergent checks the totals, balances, dates and duplicates). Cinergent then matches each receipt or invoice to its bank line, whichever arrives first, and your assistant reviews what's left. The matches are kept in the dashboard.

**Your books.** To check against QuickBooks, Xero or another system, connect it in Claude or ChatGPT as you normally would, and ask "check this statement against QuickBooks". Your assistant reads the books through that connector and sends Cinergent only the transactions for the statement period. Cinergent never connects to your books and stores no login or token for them.

Cinergent itself never calls an AI model and the plugin holds no secrets.

## Install

```sh
/plugin install dokket-reconcile@cinergent
```

Or see https://app.cinergent.io/plugins/dokket-reconcile for Codex, zip and git options.
