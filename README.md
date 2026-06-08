# PayLah Tracker 💳

**A free, private expense analyser for DBS PayLah statements.**

🔗 **[Open the app → javier-ganmw.github.io/paylahtracker](https://javier-ganmw.github.io/paylahtracker/)**

No sign-up required. Your PDF never leaves your device — everything runs in your browser.

---

## What it does

PayLah statements list two types of transactions that make it hard to calculate your real expenses:

- **DB (Debit)** — actual payments to merchants or people
- **CR (Credit)** — wallet top-ups from your bank account

PayLah Tracker filters these correctly and gives you a clean breakdown of what you actually spent, organised by category, day, and merchant.

---

## How to use

**Step 1 — Download your PayLah statement**

1. Open the DBS PayLah app
2. Go to **Profile → Statements**
3. Select the month you want and download the PDF to your device

**Step 2 — Upload to PayLah Tracker**

1. Go to [javier-ganmw.github.io/paylahtracker](https://javier-ganmw.github.io/paylahtracker/)
2. Drag and drop your PDF onto the upload area, or click **Choose PDF** to browse
3. Your dashboard will appear in seconds

**Step 3 — Explore your spending**

- **Summary cards** — total spent, average per transaction, largest payment, total top-ups
- **Category breakdown** — donut chart and ranked list showing where your money went
- **Daily spending chart** — spot your heaviest spend days at a glance
- **Transaction table** — filter by Debits/Credits, search by merchant name or category

---

## Optional: Better categorisation with Gemini AI

By default, the app categorises transactions using built-in rules that cover common PayLah merchants. For more accurate results on unusual merchants, you can add a free Gemini API key:

1. Get a free key at [aistudio.google.com](https://aistudio.google.com) (no credit card needed)
2. Click **✦ Gemini AI Key** in the top-right corner of the app
3. Paste your key — categorisation will upgrade automatically

Your API key is used only in your browser and is never stored or transmitted anywhere.

---

## Categories

| Category | Examples |
|---|---|
| Food & Dining | Hawker stalls, restaurants, food courts |
| Transport | FOMO PAY (bus/MRT), Razer Merchant (EZ-Link) |
| Groceries | FairPrice, Giant, Cold Storage |
| Healthcare | Clinics, pharmacies, medical centres |
| Shopping | Qashier merchants, Lazada, Shopee |
| Bakery & Cafe | Barcook, cafes, bread shops |
| Entertainment | Cinemas, streaming, events |
| Utilities | Hotels, telco, town council |
| Money Transfer | Send Money, PayNow to individuals |

---

## Privacy

- Your PDF is processed entirely in your browser using [PDF.js](https://mozilla.github.io/pdf.js/)
- No data is uploaded to any server
- No account, no cookies, no tracking
- Safe to use with real financial statements

---

## Compatibility

Works with **DBS PayLah statements in PDF format**. Tested on statements from 2024–2026. If your statement isn't parsing correctly, please open an issue.
