# BUSA Bank Online (Demo)

A front-end prototype of an online banking system for **BUSA Bank**, a fictional bank. It runs entirely in the browser from a single HTML file. No server, no database and no real money is involved.

> **Disclaimer:** BUSA Bank is not a real bank. All names, account numbers and transactions are sample data. Do not enter real passwords or card details.

## Features

- **Sign in / open an account**: demo login, plus a sign-up form with name and phone-number validation
- **Overview dashboard**: total balance in UGX, a 30-day balance chart, account list and recent transactions
- **Send money**: to BUSA accounts, other banks or mobile money, with fees, a daily limit (UGX 5,000,000) and a one-time code (OTP) confirmation step
- **Pay bills**: electricity (with a sample token), water, pay TV, school fees and taxes, each with a receipt
- **Loan calculator**: amount and term sliders, monthly repayment, total interest and a full repayment schedule
- **Statement**: filter by account, date range or keyword, see money in/out totals and copy as CSV
- **Profile and security**: personal details, notification settings, PIN change and a reset for the demo data
- Responsive layout for phones and desktops, with light and dark themes

## Demo login

| Field | Value |
|---|---|
| Customer ID | `demo` |
| Password | `busa2026` |
| Transaction PIN | `1234` |

## How to run

1. Download `index.html`.
2. Double-click it to open in any modern browser (Chrome, Edge, Firefox or Safari).

No installation or internet connection is required, except to load the Google Fonts. Without a connection the page falls back to system fonts.

## How data is stored

There is **no database**. Sample data is defined in the JavaScript (`seed()` function). Changes such as transfers, bill payments and PIN updates are saved in the browser's **localStorage**, so they:

- persist on the same browser and device between visits;
- are not shared with other users or devices;
- are cleared by **Profile → Reset demo data** or by clearing browser data.

## Project structure

Everything is in one file, `index.html`:

| Part | What it does |
|---|---|
| `<style>` | Layout, colours (cobalt `#1240e0`), typography (Space Grotesk and Inter), responsive rules |
| HTML sections `v-login`, `v-home`, `v-transfer`, `v-bills`, `v-loans`, `v-statement`, `v-profile` | One section per page |
| `<script>` | Sample data, page routing (using the URL `#hash`), form validation, transfers, bills, loan maths, statement filters and the balance chart (SVG) |

## Customising

- **Your name and details:** edit the `user:` line inside the `seed()` function, then use *Reset demo data*.
- **Login:** search for `busa2026` and `'demo'` in the file.
- **Colours:** change `--blue` and `--strip` at the top of the `<style>` block.

## Technologies

HTML5, CSS3 (Grid, Flexbox, `light-dark()` themes), vanilla JavaScript (ES6), SVG and the Web Storage API. No frameworks or libraries.

## Limitations and possible improvements

- No real authentication or encryption. Credentials are checked in the browser, which is not secure for real use.
- No backend. A real system would need a server (e.g. Node.js or PHP) and a database (e.g. MySQL or MongoDB) for accounts, plus secure password hashing.
- Ideas: airtime purchase, a spending-by-category chart, standing orders and an admin panel.

## Author

**[Your name]**, [your course / institution], 2026

Built with the help of an AI assistant (Claude) and then reviewed and extended by the author.

## License

For educational and portfolio use.
