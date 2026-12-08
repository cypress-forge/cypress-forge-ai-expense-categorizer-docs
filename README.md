# AI Expense & Tax Categorizer for Google Sheets

Turn a messy bank or credit card export into a Schedule C summary your accountant can read. Paste the CSV, click one menu item, and check only the rows the AI isn't sure about.

This repository holds the open-source Apps Script behind the sheet, the setup guide and the troubleshooting FAQ. The ready-made workbook (tabs, formulas, dashboard and formatting) is sold separately at **[cypressforge.dev](https://cypressforge.dev)** for $29, one time.

![Categorizing a month of transactions](assets/categorize-demo.gif)
<!-- GIF placeholder: see assets/README.md -->

## What it does

| Tab | What happens there |
| --- | --- |
| **Start Here** | Four-step quickstart and a walkthrough of Google's one-time authorization screen. |
| **Settings** | Provider (`OpenAI` or `Gemini` in `B3`), whether your bank shows purchases as positive or negative numbers (`B5`), and 12 editable Schedule C categories (`A7:A18`). Your API key is entered through the menu and stored privately, not in a cell. |
| **Transactions** | Paste `Date`, `Raw Bank Description`, `Amount`, `Account` into `A:D`. The menu **AI Expense Tools > Categorize Unprocessed Rows** fills `E:I`: Clean Merchant, Category, Tax Deductible?, Confidence and a short AI Note. |
| **Tax Summary** | `SUMIFS` and `COUNTIFS` totals: gross spend, deductible estimate (meals counted at 50%), flagged count and a category rollup. |
| **Review Queue** | A live `FILTER` of every row marked `Review`, so you only check the uncertain ones. |

What the script writes for each row:

- **Clean Merchant:** `SQ *BLUE BOTTLE #123 OAKLAND CA` becomes `Blue Bottle Coffee`. Processor prefixes, store numbers and city codes are removed.
- **Category:** always one of the categories on your Settings tab (or `Personal / Not Deductible`). Anything else is rejected and the row is sent to review.
- **Tax Deductible?:** `Yes`, `Partial (50%)` or `No - Personal`.
- **Confidence:** `High` or `Review`. Amazon, Walmart, Target, Costco, Venmo, PayPal, Zelle and Cash App always go to review, because they sell both business and personal things.

## Bring your own key

You use your own OpenAI or Google Gemini API key, so there is no subscription and no middleman.

| Provider | Model | Rough cost per 1,000 transactions* |
| --- | --- | --- |
| OpenAI | `gpt-6-luna` | about $0.03 |
| Google Gemini | `gemini-3.5-flash-lite` | see [Gemini pricing](https://ai.google.dev/gemini-api/docs/pricing); a free tier may cover light use |

\*Estimated from list prices when this was written: around 2,000 input and 1,250 output tokens per 25-row batch. Check [OpenAI pricing](https://openai.com/api/pricing/) and [Gemini pricing](https://ai.google.dev/gemini-api/docs/pricing) for current rates.

**Changing the model.** AI providers retire older models from time to time. Use **AI Expense Tools > Set AI Model** to switch to a newer one (any model name from your provider's model list); leave it blank to go back to the default above. The choice is saved to your account, like your key.

## Bring your own key, kept private

Your key is entered with **AI Expense Tools > Set API Key** and saved to your Google account's private script storage, never in a cell. People you share the sheet with can't see it, and it doesn't travel with copies of the sheet.

## How the script works

- **25 rows per request.** Rows are sent in batches of 25, and results are written after each batch. A long import never loses finished work.
- **Stays under Google's time limit.** Apps Script stops any run at 6 minutes. The script stops itself at about 4.5 minutes and tells you to run the menu again; it picks up where it left off.
- **Static values, not formulas.** Results are written once as plain text. There are no `=AI()` formulas, so reopening or recalculating the sheet never re-runs anything or spends credits.
- **Only unprocessed rows.** Rows that already have a Category are skipped. To redo a row, select it and use **Re-run Selected Rows**.
- **Retries politely.** Rate limits (HTTP 429) and temporary server errors are retried with backoff. A bad key stops the run straight away with a plain-English message.

## Where your data goes

- Your transactions are sent only to the AI provider you choose in `Settings!B3`, using your key. Nothing is sent to Cypress Forge.
- The script asks for the narrowest Google permissions it can: this one spreadsheet (`spreadsheets.currentonly`), outside requests to the AI provider (`script.external_request`) and menus and pop-ups (`script.container.ui`). See [`src/appsscript.json`](src/appsscript.json).
- OpenAI and Google each publish how they handle API data. Read their policies if your data is sensitive.

## Files

```
src/
  Code.gs          Menu, batching, validation and sheet writes
  AiClient.gs      OpenAI and Gemini calls, retries, JSON parsing
  appsscript.json  Manifest with the permission list
docs/
  setup.md         Step-by-step setup, including the authorization screens
  troubleshooting.md  FAQ and error messages
assets/            Preview GIFs and screenshots
```

## Using the script without the paid workbook

The code is MIT licensed. You can paste `Code.gs` and `AiClient.gs` into any sheet that has `Settings` and `Transactions` tabs laid out as above. The paid workbook saves you building the tabs, the Tax Summary formulas, the Review Queue and the formatting yourself.

## Not tax advice

This tool sorts transactions and estimates deductions. It does not file taxes or replace a tax professional. Always review the results, especially anything marked `Review`, before you rely on them.

## Support

Read [troubleshooting](docs/troubleshooting.md) first. Bugs in the script: open an issue here. Questions about a purchase: support@cypressforge.dev.
