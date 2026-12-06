# Flow — payday money planner

A small, private, browser-based planner for organizing transfers from a salary account to the accounts used for automatic debits. Add a bill, its due date, transfer amount, source and destination accounts, and a processing buffer. Flow calculates a suggested move-by date and lets you mark transfers and payments as complete.

## Run it

Open `index.html` in a modern browser. No installation, build step, server, or external dependency is required. It can also be hosted as a static site (for example, with GitHub Pages).

## Privacy and safety

- Your plan is saved in this browser's `localStorage` on this device.
- The app does not connect to banks, store credentials, initiate transfers, or make payments. Use your bank's own app to make and verify transfers.
- Avoid using a shared device; clearing browser storage will delete the plan. This prototype does not sync or back up data.
- Move-by dates are reminders, not guarantees. Bank processing times, weekends, holidays, available balances, and scheduled debit rules vary. Leave a suitable buffer and verify each payment with your bank.

This is a planning tool, not financial advice or a banking service.
