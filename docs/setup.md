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
| `B3` | `OpenAI` or `Gemini` (use the dropdown) |
| `B5` | How your bank shows purchases: `Positive numbers` or `Negative numbers`. Open your export: if a $20 purchase shows as `-20.00`, pick Negative. The Tax Summary and the AI both use this. |
| `A7:A18` | Your tax categories. The defaults follow Schedule C; rename or replace any of them. |

![Settings tab](../assets/settings.png)

## 4. Authorize the script and save your key (one time)

1. Reload the sheet. After a few seconds an **AI Expense Tools** menu appears to the right of **Help**.
2. Click **AI Expense Tools > Set API Key**.
3. Google shows **Authorization required**. Click **Continue** and pick your account.
4. You may see **Google hasn't verified this app**. That's normal for a script that lives inside your own sheet. Click **Advanced**, then **Go to AI Expense Categorizer (unsafe)**.
5. Review the permissions and click **Allow**.
6. Click **Set API Key** again, paste your key and click **OK**. It's saved privately to your account, not in a cell.
7. Click **Test API Connection**. You should see "OpenAI is connected" (or Gemini).

![Authorization screens](../assets/authorize.gif)

The script can only reach this spreadsheet and your chosen AI provider. The full permission list is in [`src/appsscript.json`](../src/appsscript.json).

## About your API key

The key is never typed into a cell. **Set API Key** saves it in the script's private storage for your Google account (Apps Script *User Properties*). That means:

- Nobody you share the sheet with can see it, and each person who uses a shared copy sets their own key.
- It isn't copied when someone makes a copy of the sheet.
- **Remove API Key** deletes it. You can also delete or rotate the key at any time from your OpenAI or Google account.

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
5. Create `Settings` and `Transactions` tabs laid out as in steps 3 and 5 above, save, reload the sheet and use **Set API Key**.
