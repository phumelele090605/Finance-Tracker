# Ledger: Personal Finance Tracker

A simple, no-dependency web app for tracking income and spending. Add transactions, see your balance and a category breakdown, and filter by month. Your data stays in your browser.

**Live demo:** _add your GitHub Pages link here_

![Screenshot](screenshot.png)

## Features

- Add income and expenses with category, date, and an optional note
- Live balance, total income, and total spent, with an income vs. spending bar
- Spending breakdown by category
- Filter by month or view all time
- Switch currency (ZAR, USD, EUR, GBP)
- Export all transactions to CSV
- Data saved in the browser with `localStorage`
- Responsive layout, light and dark mode, keyboard accessible

## Tech

HTML, CSS, and vanilla JavaScript. No frameworks or build step.

## Run it locally

1. Clone the repo: `git clone https://github.com/YOUR-USERNAME/finance-tracker.git`
2. Open `index.html` in your browser.

## Deploy with GitHub Pages

Repo **Settings → Pages → Deploy from a branch → main / root**. Your site will be live in a minute or two.

## What I learned

- Managing app state and re-rendering the UI from data
- Persisting data with `localStorage`, including handling failures
- Formatting currency and dates with the `Intl` API
- Escaping user input before putting it in the DOM

## Ideas for next steps

- [ ] Edit existing transactions
- [ ] Monthly budgets per category with progress bars
- [ ] Charts with Chart.js
- [ ] Recurring transactions
- [ ] Import from CSV
- [ ] Rebuild in React, then add a Node/Express backend
