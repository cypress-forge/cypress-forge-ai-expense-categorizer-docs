# Troubleshooting and FAQ

## The AI Expense Tools menu doesn't appear

Reload the page and wait about 10 seconds. If it still isn't there, open **Extensions > Apps Script**, choose `onOpen` in the function dropdown and click **Run** once. If you made the copy with a work or school account, your administrator may block scripts; try a personal Google account.

## "Google hasn't verified this app"

Expected. The script lives inside your own copy of the sheet, and Google shows this for any script that isn't published to its Marketplace. Click **Advanced > Go to ... (unsafe)**. You can read every line of the code in this repository before you allow it.

## "OpenAI rejected the API key (HTTP 401)"

- Check `Settings!B2` for extra spaces or a cut-off key.
- Check `Settings!B3` matches the key: an OpenAI key (`sk-...`) won't work with `Gemini`, and the other way round.
- For OpenAI, make sure the account has credit under **Billing**.

## "Rate limit or quota reached (HTTP 429)"

You've hit your provider's per-minute limit, or run out of credit or free-tier quota. Wait a minute and run the menu again; finished rows are kept. New OpenAI accounts and Gemini's free tier have the lowest limits.

## "Stopped early to stay under Google's 6-minute script limit"

Normal for big imports (roughly 1,500+ rows). Run **Categorize Unprocessed Rows** again and it continues from the first empty row.

## Some rows say "AI skipped this row"

The AI occasionally leaves a row out of its answer. Select those rows and use **AI Expense Tools > Re-run Selected Rows**.

## A row says the AI suggested a category that isn't in Settings

The script only accepts the categories in `Settings!A7:A18`. Either pick the right one by hand, or add the missing category to Settings and re-run the row.

## Why is every Amazon (or Venmo, PayPal...) row marked Review?

On purpose. These merchants mix business and personal purchases, and a bank description doesn't say which it was. Check them against your receipts.

## Can I re-run everything after changing my categories?

Yes. Select the rows on **Transactions** and use **Re-run Selected Rows**. It overwrites columns `E:I` for those rows only.

## Does it cost API credits every time I open the sheet?

No. Results are written as plain values once. Opening, sorting or recalculating the sheet never calls the AI.

## Is my API key safe in the sheet?

The key is stored in `Settings!B2` of your own copy. Anyone you share the sheet with can see it, so don't share the sheet with edit or view access unless you trust them, or remove the key first. You can also set a monthly spend limit in your OpenAI or Google account.

## My bank's dates or amounts look wrong

The script reads whatever is in `A:D`. If amounts came in as text (for example `$1,234.00` with a currency sign), use **Format > Number > Number** on column C before running. Some banks export spending as positive numbers; that's fine, the AI handles both.

## Is this tax advice?

No. It's a sorting tool. Your tax professional makes the final call.

## Still stuck?

Open an issue in this repository with the error message (remove your API key and any account numbers first). Purchase questions: support@cypressforge.dev.
