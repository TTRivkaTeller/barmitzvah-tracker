# Simcha Ledger

A private budget and payment tracker for a bar mitzvah. Plan what each thing should cost, record the real price once it is booked, and log every deposit and payment, so you always know what is paid and what is left.

**Open it:** https://ttrivkateller.github.io/barmitzvah-tracker/

## What it does

- **Overview:** what is paid so far against what is expected, how you stand against the budget, spending by category, and payments coming up.
- **Items:** every item grouped by category, with search and filters (still to pay, partly paid, over budget, paid in full).
- **Item details:** planned cost, real price, payments (deposits, instalments, the balance), parts with their own prices that can be split into separate items, a repeating payment plan (like lessons), and shop, phone and notes.
- **Settings:** the bar mitzvah date for the countdown, an overall budget, categories, backup and restore, and export to a spreadsheet (CSV).

## Privacy

Everything is saved in your browser on your own phone (localStorage). Nothing is sent anywhere. Save a backup from Settings now and then, especially before changing phones.

## Install

In Chrome on Android, tap the menu and choose **Install app**. On iPhone, open it in Safari, tap Share, then **Add to Home Screen**. It works offline once opened.

## Development

No build step. Open `index.html`, or serve the folder with `python3 -m http.server 8000`.
