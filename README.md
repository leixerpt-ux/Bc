# BUSINESS CONTROL PRO — release candidate

A mobile-friendly business and personal finance workspace.

## Included workflows
- Product catalog, inventory on hand, stock receipts and weighted-average unit cost.
- Sales linked to products and customers; sales reduce stock and calculate merchandise cost, gross profit, delivery/other costs and net estimate.
- Customer CRM with type, status, interests, contact information and purchase history.
- Business operating expenses and separate personal ledger.
- Delivery instructions, map lookup and share sheet / WhatsApp handoff.
- Supplier directory.
- Customer receivables from unpaid/part-paid sales; payment history and balances.
- Payables/debts with due dates and partial payments.
- CSV exports and JSON backup/restore.
- Spanish/English selector, contextual help, mobile navigation and installable PWA shell.

## Important limitations (transparent)
- Data is stored in this browser using localStorage. It does not sync between devices and is not a cloud database.
- The PIN is a convenience lock on this device, not secure server authentication. Anyone with browser/devtools access may be able to inspect local data. Do not store highly sensitive data.
- No automatic bank feeds, tax filing, invoice e-mailing, live traffic/ETA, payment processing or multi-user permissions. Delivery time and distance must be checked in a maps app and entered manually.
- The app is an operational ledger, not certified accounting software. Validate records with your accountant/tax professional.
- Back up regularly using Reports → JSON backup. Keep a copy outside the phone.

## Publish with GitHub Pages
Upload the contents of this folder (not the parent folder) to the repository root. In Settings → Pages, select Deploy from a branch, `main`, `/ (root)`.

## Data compatibility
The app retains the existing `bc_pro_v2` localStorage key so earlier data in the same browser may be picked up. Make a JSON backup before replacing a deployed version.
