# BUSINESS CONTROL V4 — Bilingual local edition

A mobile-responsive, Spanish/English prototype for managing a small business and personal finances in separate workspaces.

## Included
- Business and Personal workspaces.
- Spanish / English interface.
- Quick entry for income, expenses, sales, purchases, transfers and reserves.
- Customer CRM with automatic customer creation on a sale, purchase history, product interests and editable customer segments.
- Product list with unit cost, price and stock; sales can reduce stock when the product name matches.
- Bills, due dates, payment status, debt and receivable tracking.
- Overview, cash position estimate, CSV export and JSON backup/restore.
- Feature guide explaining each module in both languages.

## Run
Upload `index.html`, `manifest.webmanifest`, and `sw.js` to the root of a static host such as GitHub Pages. Open the published site on your phone. It stores data in that browser's local storage.

## Important limitations
This is a local prototype, not a cloud accounting platform. It has no bank sync, multi-user access, authentication, cloud backup, tax compliance, or server database. Back up regularly. Financial totals are based only on entered data. Internal transfers should not be entered as income/expense; cross-workspace business withdrawals need linked transfer accounting in a future release. Review records before relying on reports.


## Delivery & Driver Pay (V4 update)

The Business workspace includes a delivery calculator. Configure the agreed base fee, hourly driving rate, per-kilometre rate and waiting rate. Enter one-way distance and driving minutes; enable return trip to double both. Tolls/parking are added. The calculated driver pay is included in a WhatsApp order message, and deliveries are saved locally.

Important: this build does not automatically retrieve live traffic or route duration. Enter the estimate after checking Google Maps using the route button. Rates are configurable and are not presented as universal market rates.
