URL: https://econumo.com/docs/user-guide/csv-import-export/

# CSV Import & Export

This section provides an overview of 'CSV Import & Export' in Econumo.

## In this section

- [Exporting your transactions to CSV](/docs/user-guide/csv-import-export/#exporting-your-transactions-to-csv)
- [Importing transactions from CSV](/docs/user-guide/csv-import-export/#importing-transactions-from-csv)
- [Importing a bank statement (PDF, photo or text)](/docs/user-guide/csv-import-export/#importing-a-bank-statement-pdf-photo-or-text)

---
## Exporting your transactions to CSV

You can export your transactions to a CSV file for use in other applications
or for backup purposes.

To export your transactions:

1. Navigate to **Settings → Import & export**.
2. Click on **Export CSV**.
3. Select the account(s) you want to export transactions from.
4. Click **Export** to download the CSV file.

<ScreenshotSet>

</ScreenshotSet>

---
## Importing transactions from CSV

Econumo allows you to import transactions from a CSV file. This is useful for
migrating data from other financial applications or for bulk adding
transactions.

CSV import requires the CSV file to be in a specific format. It must be
comma-separated values and include the following columns: Date, Amount, and
Account name. Optional columns are: Category, Description, Tags, and Payee
(Sender/Recipient).

The "Amount" column should contain positive values for income and negative
values for expenses. Alternatively, you can choose to import data from two
columns, "Inflow" and "Outflow," instead of "Amount".

To import transactions from a CSV file:

1. Navigate to **Settings → Import & export**.
2. Click on **Import file**.
3. Choose the CSV file you want to import (up to 10 MB).
4. Map the CSV columns to the corresponding fields in Econumo — the required
   fields (Account, Date, Amount) are marked with an asterisk.
5. Click **Import** to add the transactions to your account.

<ScreenshotSet>

</ScreenshotSet>

**Note**
Example CSV format:
```csv
account_name,category,description,tag,payee,amount,spent_at
"Credit Card",Groceries,,,Costco,-500,"2026-01-04 13:01:32"
"Credit Card",Gas,,,Chevron,-50,"2026-01-04 13:01:51"
"Credit Card",Gifts,,,Costco,-100,"2026-01-04 13:03:51"
"Credit Card","Car Service",,car,,-150,"2026-01-04 13:04:51"
Cash,,,,,500,"2026-01-04 12:59:09"
Cash,Salary,,,,5000,"2026-01-04 13:02:17"
Cash,,"Transfer of 1000 USD to Savings",,,-1000,"2026-01-04 13:04:07"
Savings,,"Transfer of 1000 USD from Cash",,,1000,"2026-01-04 13:04:07"
Savings,,,,,20000,"2026-01-04 13:01:01"
```

---
## Importing a bank statement (PDF, photo or text)

When AI is available, the same import wizard also reads a bank statement that
is not a spreadsheet: you choose the file and continue through the usual steps
to the final check, as with a CSV.

Supported files (up to 10 MB):

- a PDF, with selectable text or scanned pages;
- a photo of a paper statement: JPEG, PNG or WebP;
- a text file that is not a table of columns.

What you need:

- AI is set up on your Econumo server. A self-hosted
  server needs an AI provider such as OpenRouter configured by whoever runs it.
- **Use AI features** and **Analyze import files** are on under
  **Settings → Personal settings → AI features**. With either off, the wizard
  accepts CSV files only.

To import a statement:

1. Navigate to **Settings → Import & export** and click **Import file**.
2. Choose the statement file.
3. Econumo asks **Read this statement with AI?**. Click **Read with AI** to
   continue, or **Cancel** to send nothing.
4. Pick the account, check the transactions that were read, and click
   **Import**.

**What the AI sees**
If you confirm, the whole file goes to the AI service configured on your
server, so it sees every amount, date and description, and any names or
account numbers printed on the statement. You are asked again for every file.
Econumo saves nothing until you click
**Import**, and the file's contents are not logged.

What the AI provider keeps afterwards is governed by the provider's own terms
and by the settings of whoever runs your server, for example OpenRouter's
logging and data-retention options. On a self-hosted server, check them before
you read a statement.

Good to know:

- A very long statement may be read only in part. Econumo says so, and you can
  import the rows that were read and the rest from a shorter file.
- Amounts are read from your side: money out is negative. If a credit-card
  statement comes out the other way round, use the flip on the Amount step.
- A statement is read as one account. If its currency differs from the account
  you pick, Econumo notes it and imports the amounts as they are.
- Check the preview: an AI can misread a blurry photo, and rows it could not
  read are shown for you to fix or skip.
