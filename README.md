# PocketLedger — Expense Tracker
A responsive, offline-friendly mini project using HTML, CSS and vanilla JavaScript. No dependencies or backend.

## Run
Extract the ZIP and open index.html in Chrome or Edge. Alternatively open the folder in VS Code and use Live Server. Use the same browser and URL to retain saved data.

## Features
- Add, edit and delete income and expenses with categories and dates.
- Automatic balance and totals, category spending bars.
- Search and filter by transaction type and month.
- Export all transactions to CSV.
- Browser localStorage persistence; amounts stored as integer paise to avoid ordinary decimal rounding errors.

## Files
- index.html: semantic page structure and form.
- style.css: responsive layout and styling.
- script.js: validation, CRUD, calculations, filtering, storage and export.

## Demo
Add income of ₹5,000, then expenses of ₹500 (Food) and ₹200 (Travel). Balance should be ₹4,300. Edit the food expense to ₹600; balance should become ₹4,200. Delete travel; balance should become ₹4,400. Refresh and check persistence. Try search, month filters and CSV export.

## Limitations
Data is local to the browser and is not encrypted or synced. Clearing site data can erase records. Some browsers restrict localStorage for file URLs; use Live Server if necessary. No bank integration or authentication. Summary and chart always show all records; filters apply only to history. CSV exports all records.
