# Setup

Takes about 5 minutes. You need a Google account and an API key from OpenAI or Google.

## 1. Make your copy

Open the link in the PDF from your purchase. Google asks **Make a copy?**. Click **Make a copy**. The copy is yours alone; nobody else, including Cypress Forge, can see it.

## 2. Get an API key

Pick one provider.

**OpenAI**

1. Go to [platform.openai.com/api-keys](https://platform.openai.com/api-keys) and sign in.
2. Click **Create new secret key**, name it (for example `Expense sheet`) and copy it. It starts with `sk-`.
3. Add a few dollars of credit under **Billing**. API keys don't work on a $0 balance.

**Google Gemini**

1. Go to [aistudio.google.com/apikey](https://aistudio.google.com/apikey) and sign in.
2. Click **Create API key** and copy it.
3. The free tier works for small imports. For larger ones, turn on billing in Google AI Studio.

## 3. Fill in Settings

| Cell | What to enter |
| --- | --- |
| `B2` | Your API key |
| `B3` | `OpenAI` or `Gemini` (use the dropdown) |
| `A7:A18` | Your tax categories. The defaults follow Schedule C; rename or replace any of them. |

![Settings tab](../assets/settings.png)

## 4. Authorize the script (one time)

1. Reload the sheet. After a few seconds an **AI Expense Tools** menu appears to the right of **Help**.
2. Click **AI Expense Tools > Test API Connection**.
3. Google shows **Authorization required**. Click **Continue** and pick your account.
4. You may see **Google hasn't verified this app**. That's normal for a script that lives inside your own sheet. Click **Advanced**, then **Go to AI Expense Categorizer (unsafe)**.
5. Review the permissions and click **Allow**.
6. Run **Test API Connection** again. You should see "OpenAI is connected" (or Gemini).

![Authorization screens](../assets/authorize.gif)

The script can only reach this spreadsheet and your chosen AI provider. The full permission list is in [`src/appsscript.json`](../src/appsscript.json).

## 5. Categorize

1. Export transactions from your bank or card as CSV.
2. Paste them into **Transactions** starting at `A2`: `Date`, `Raw Bank Description`, `Amount`, `Account`. Reorder the CSV columns first if your bank uses a different order.
3. Click **AI Expense Tools > Categorize Unprocessed Rows**.
4. When it finishes, open **Review Queue** and check those rows. Edit any value directly; the script won't overwrite rows that already have a category.
5. **Tax Summary** updates on its own.

![Categorizing](../assets/categorize-demo.gif)

## Installing the script in your own sheet (open-source route)

1. In any Google Sheet, open **Extensions > Apps Script**.
2. Replace the contents of `Code.gs` with [`src/Code.gs`](../src/Code.gs).
3. Add a script file named `AiClient` and paste [`src/AiClient.gs`](../src/AiClient.gs).
4. Click the gear (**Project Settings**), tick **Show "appsscript.json" manifest file**, and replace it with [`src/appsscript.json`](../src/appsscript.json).
5. Create `Settings` and `Transactions` tabs laid out as in step 3 and 5 above, save, and reload the sheet.
