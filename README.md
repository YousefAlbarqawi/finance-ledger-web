# Finance Ledger Web

React front end for a double entry bookkeeping app. You create and edit journal entries, check that debits and credits balance, and build profit and loss statements and balance sheets for a date range. The backend is in [finance-ledger-api](https://github.com/YousefAlbarqawi/finance-ledger-api).

Built in 2022.

## Stack

- React 18 with Create React App
- React Router 6
- Bootstrap 5
- Axios through one shared instance in `src/helper/API.js`

## Structure

```
src/
  Pages/        Home, JournalEntries, CreateNewJournalEntry, EditJournalEntry,
                ViewJournalEntry, Reports, CreateReport, EditReport,
                ShowReports, ViewReport
  Components/   JournalEntry, SummaryCard, NavBar, RouteBars, PageWrapper
  Routing.js    all routes in one place
```

`Coding GuideLines.md` and `Folders Structure.md` are the conventions the project was written against.

A journal entry form lets you add as many account lines as you need, each with a debit or a credit. Reports are created from a form with a date range, accounting method, rounding, footer text and whether to show account codes or hide zero balances. The API saves those settings and recalculates the numbers every time you open the report.

## Running locally

```bash
npm install
npm start
```

Set the API address in `src/helper/API.js`.
