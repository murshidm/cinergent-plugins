# Dokket Reconcile

Reconcile bank statements against QuickBooks Online from Claude or Codex.

1. Install the plugin (see https://app.cinergent.io/plugins/dokket-reconcile).
2. Upload statements (PDF, CSV or photos) in the Cinergent dashboard. They wait there as pending items.
3. In Claude or Codex, ask anything about your statements, or run `/inbox`. On first use, sign in to Cinergent; your organization must have Dokket Reconcile.

Your own Claude or Codex reads the statements: the plugin first processes anything waiting, saves the entries (Cinergent checks the totals, balances, dates and duplicates), then answers your question. Cinergent itself never calls an AI model and the plugin holds no secrets.

## Install

```sh
/plugin install dokket-reconcile@cinergent
```

Or see https://app.cinergent.io/plugins/dokket-reconcile for Codex, zip and git options.
