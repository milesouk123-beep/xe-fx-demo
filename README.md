# Xe-style FX platform demo

Two single-file, front-end replicas of the Xe web properties:

- **`index.html`** — the business app: dashboard with a live rate checker, recipients,
  ledger, transactions, reports and payment methods. Sidebar routing, saved records,
  CSV exports and a send-money flow that posts to the ledger.
- **`home.html`** — the xe.com marketing page: converter, rate chart, GBP rates table
  and a three-step send-money demo.

**Live:** https://milesouk123-beep.github.io/xe-fx-demo/
Marketing page: https://milesouk123-beep.github.io/xe-fx-demo/home.html

No build step, no server, no dependencies — each file is the whole app. Rates are fetched
in the browser from the free [Frankfurter](https://frankfurter.dev) API (ECB reference
rates) with bundled demo rates as a fallback.

## The business app

| Route | Screen |
| --- | --- |
| `#/` | Home — Send / Forward rate checker, recent activity |
| `#/recipients` | Recipients — filters, add-recipient dialog |
| `#/ledger-view` | Ledger view — currency and date filters, credit/debit/balance, CSV export |
| `#/transactions` | Transactions — search, status/type filters, column chooser, CSV export |
| `#/reports` | Reports — account statement, outstanding transactions, mark to market |
| `#/payments` | Payments (empty state) |
| `#/payment-methods` | Payment methods — bank account and card dialogs, bank-transfer steps |
| `#/market-orders` | Market orders (empty state) |
| `#/rate-alerts` | Rate alerts (empty state) |

"Send money" creates a contract with a reference like `XE-AB12CD34`; it appears in recent
activity, transactions and the ledger. Recipients and payment methods persist in
`localStorage`, so the portal can be reloaded without losing them. Clearing site data
resets it to the empty captured state.

## What is simulated

No authentication, KYC, balances, payment rails or settlement. Balances are derived
arithmetically from the contracts you create in the browser; no money moves anywhere.
Card and bank details are stored only in `localStorage` on your device — never posted to a
server. Do not enter real card numbers.

## Notice

Unofficial, non-commercial demo. Not affiliated with, endorsed by, or connected to Xe.com.
The Xe name and logo are trademarks of their owner and are used here only to illustrate a
layout study; replace them before any commercial use.

## Local use

Open `index.html` in any browser, or serve the folder statically. The two pages link to
each other; everything else is self-contained (inline CSS, JS and font).
