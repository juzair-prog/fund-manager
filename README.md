# Fund Manager

A simple personal finance dashboard to track income, expenses, and money owed to you. It runs entirely in the browser, with no backend and no login.

**Live demo:** https://juzair-prog.github.io/REPLACE-WITH-REPO-NAME/

<!-- Add a screenshot here after deploying:
![Fund Manager screenshot](screenshot.png)
-->

## Features

- Add **Income**, **Expense**, and **Due to me** (money others owe you) transactions
- Live **profit / loss** status with the current balance at the top
- **Payment accounts**: Cash, Savings, Bank Account, and Credit Card, with a balance for each, so you can see where your money is
- **Monthly Overview** bar chart comparing income and expense for each month
- **Expense Breakdown** donut chart by category
- Category options that change with the transaction type
- Mark a "Due to me" item as received, and it converts into income
- Delete transactions
- Responsive layout: bottom navigation on mobile, two-column dashboard on desktop
- Charts show empty states until you add real data

## Tech used

- HTML
- CSS (custom properties, Grid, Flexbox, `conic-gradient` for the donut chart)
- Vanilla JavaScript (no frameworks, no libraries)
- Browser `localStorage` for saving data

## How it works

1. Every transaction is an object (`id`, `type`, `amount`, `label`, `category`, `account`, `date`) stored in an array.
2. On every change, the array is saved to `localStorage` and the whole dashboard is re-rendered from it.
3. Balance = total income − total expenses. "Due to me" amounts are tracked separately and do not count toward the balance until marked as received.
4. Account balances = income into that account − expenses from that account.
5. The charts are drawn with plain CSS and HTML. No chart library is used.

## Run locally

No installation or build step is needed. Download the repo and open `index.html` in a browser.

## Limitations

- **Data is stored only in your browser's `localStorage`.** Clearing browser data or switching devices means the data will not be there. Data is also not synced between devices.
- There is no login, backend, or database.
- Single currency (₹).
- No edit option for existing transactions yet (you can delete and re-add).

## Ideas for future improvements

- Edit transactions
- Month / date-range filter
- Export to CSV
- Optional cloud sync with a backend

## About this project

This is a personal learning project built as a frontend exercise. It was built with AI assistance (Claude), and I am working through the code to understand and extend it.

## Author

K Muhammad Jusair, [GitHub](https://github.com/juzair-prog)
