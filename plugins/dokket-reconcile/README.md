# Dokket Reconcile

Match bank statements to receipts, invoices and bills from Claude, ChatGPT or Codex.

1. Set up Claude or ChatGPT from the Connections page of your Cinergent dashboard (https://app.cinergent.io/connections).
2. Upload bank statements and receipts/invoices together (PDF, CSV or photos) in the Cinergent dashboard. They wait there as pending items.
3. In Claude, ChatGPT or Codex, ask anything about them (or run `/dokket-inbox` in Claude). On first use, sign in to Cinergent; your organization must have Dokket Reconcile.

Your own Claude, ChatGPT or Codex reads the files: the plugin first processes anything waiting and saves statement lines and documents (Cinergent checks the totals, balances, dates and duplicates). Cinergent then matches each receipt or invoice to its bank line, whichever arrives first, and your assistant reviews what's left. The matches are kept in the dashboard.

Cinergent itself never calls an AI model and the plugin holds no secrets.

## Set up

Sign in at https://app.cinergent.io/connections and follow the steps for Claude or ChatGPT.

For Claude Code, Codex and other apps, see https://app.cinergent.io/plugins/dokket-reconcile.
