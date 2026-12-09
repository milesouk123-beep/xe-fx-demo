# Xe-style FX platform demo

A single-file, front-end replica of the xe.com home page: live ECB mid-market rates,
converter, rate chart, GBP rates table and a three-step send-money demo flow.

**Live:** https://milesouk123-beep.github.io/xe-fx-demo/

No build step, no server, no dependencies — `index.html` is the whole app. Rates are
fetched in the browser from the free [Frankfurter](https://frankfurter.dev) API (ECB
reference rates) with bundled demo rates as a fallback.

## What is simulated

No accounts, authentication, KYC, balances, payment rails or settlement. The fee and
delivery estimate are illustrative and no money is moved anywhere.

## Notice

Unofficial, non-commercial demo. Not affiliated with, endorsed by, or connected to Xe.com.
The Xe name and logo are trademarks of their owner and are used here only to illustrate a
layout study; replace them before any commercial use.

## Local use

Open `index.html` in any browser, or serve the folder statically.
