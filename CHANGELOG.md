# Changelog

## 1.1.0 - 2026-12

- Default OpenAI model is now `gpt-6-luna` (OpenAI shuts down `gpt-4o-mini` on January 14, 2027). Default Gemini model is now `gemini-3.5-flash-lite` (Google no longer offers `gemini-2.5-flash` to new API users).
- New menu item **Set AI Model** to switch models without editing code; the choice is saved privately to your account.
- Newer OpenAI models are sent `reasoning_effort: none` instead of `temperature`; Gemini 2.5 keeps thinking turned off.
- New `Settings!B5` (**Purchases show as**): tells the Tax Summary and the AI whether your bank exports purchases as positive or negative numbers, so totals come out right either way and purchases aren't mistaken for refunds. Summary formulas now cover every row, not just the first 1,000.
- A retired or unknown model now shows a clear message pointing to **Set AI Model**.

## 1.0.0 - 2026-11

- API key is set from the menu (**Set API Key** / **Remove API Key**) and stored in private User Properties instead of a Settings cell. Keys typed into the old cell are moved automatically.
- First public release of the Apps Script: OpenAI (`gpt-4o-mini`) and Gemini (`gemini-2.5-flash`) support, 25-row batching, time-limit safe runs, Review Queue rules for mixed-use merchants.
