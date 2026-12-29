# VendorBridge

A billing and invoicing web app for small businesses.

## What it does

- **Customers:** add, edit and search customers, or import a list from Excel
- **Invoices:** fill in line items, then print the invoice or save it as a PDF
- **Reports:** filter past bills by date and customer, then export them to Excel or CSV
- **Several businesses:** each owner has a separate profile and login

## Built with

React · PrimeReact · Tailwind CSS · Firebase Realtime Database · jsPDF · SheetJS (xlsx)

## Where things are

| Path | What's inside |
| --- | --- |
| `src/Users/` | Customer list, forms and Excel import |
| `src/Billing/` | Invoice form, printing and PDF |
| `src/Report/` | Bill history, filters and export |
| `src/Dashboard/` | Owner dashboard |
| `src/api.js` | All database reads and writes |

## Status

This repository holds the app's source code. `package.json` isn't included, so it can't be installed and run as it is.

The longer-term plan is a full procurement tool, with vendors, quotations, approvals and purchase orders. Those parts aren't built yet.
