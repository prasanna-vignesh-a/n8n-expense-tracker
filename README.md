# 💸 Automated Expense Tracker — n8n Agentic Workflow

> Monitors bank and credit card alert emails in real time, extracts transaction data using AI, and automatically logs every expense to a Google Sheet — zero manual entry.

---

## 📌 Overview

This workflow listens for transaction alert emails from any bank or credit card via Gmail, uses **Google Gemini** to intelligently extract and categorize the transaction details, parses the structured output, and appends a clean row to a **Google Sheets expense tracker** — all within seconds of receiving the email.

**Result:** Fully automated personal finance tracking with no manual data entry.

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│           GMAIL TRIGGER (Poll every minute)             │
│   Watches for alert emails from any bank or credit card  │
└───────────────────────┬─────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────┐
│           AI AGENT (Google Gemini)                      │
│   Extracts: Date, Bank, Merchant, Amount,               │
│   Currency, Category, Type (Debit/Credit)               │
└───────────────────────┬─────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────┐
│           JSON PARSER (JavaScript Code Node)            │
│   Parses AI output string → structured data fields      │
└───────────────────────┬─────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────┐
│           GOOGLE SHEETS (Append Row)                    │
│   Logs transaction to "Transaction Tracker" sheet       │
└─────────────────────────────────────────────────────────┘
```

---

## ⚙️ Tech Stack

| Layer | Tool |
|---|---|
| Workflow Orchestration | n8n |
| Email Trigger | Gmail Trigger node (polls every minute) |
| AI Extraction | Google Gemini (via n8n AI Agent node) |
| Output Parsing | n8n Code node (JavaScript) |
| Data Storage | Google Sheets |

---

## 🔄 Workflow Breakdown

### 1. Gmail Trigger
- Polls Gmail every minute for new emails
- Filters for bank and credit card alert emails by sender address
- Includes spam/trash folder to catch misfiled alerts
- Works with any bank or credit card that sends email notifications

### 2. AI Agent (Gemini)
- Receives the email sender and snippet as input
- Extracts all transaction fields: Date, Bank, Merchant, Amount, Currency, Type
- Categorizes into one of: Groceries, Dining, Utilities, Subscriptions, Transport, Shopping, Miscellaneous
- Cleans up merchant names (e.g. `POS*ZOMATO #4521` → `Zomato`, `AMZN*MKTP` → `Amazon`)
- Returns a raw JSON object — no markdown, no extra text

### 3. JSON Parser (JavaScript)
- Parses the AI's JSON string output into proper n8n data fields
- Handles errors gracefully if the AI output can't be parsed

### 4. Append to Google Sheets
- Appends a new row to the Transaction Tracker sheet
- Columns: Date, Bank, Merchant, Amount, Type, Category

---

## 📊 Google Sheet Structure

| Date | Bank | Merchant | Amount | Type | Category |
|---|---|---|---|---|---|
| 2025-03-01 | HDFC Bank | Zomato | 450 | Debit | Dining |
| 2025-03-02 | ICICI Bank | Swiggy | 320 | Debit | Dining |
| 2025-03-03 | Axis Credit Card | Amazon | 1299 | Debit | Shopping |


---

## 📁 Repository Structure

```
n8n-expense-tracker/
├── README.md
├── flows/
│   └── expense-tracker.json              # Full workflow export (sanitized)
└── screenshots/
    └── workflow-overview.png             # n8n canvas screenshot
```

---

## 🚀 How to Import & Run

1. Start n8n using Docker:
   ```bash
   docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
   ```

2. Open `http://localhost:5678` in your browser

3. Go to **Workflows → Import from file**

4. Import `expense-tracker.json` from the `/flows` folder

5. Add your credentials in n8n:
   - Gmail OAuth (Google account)
   - Google Gemini API key
   - Google Sheets OAuth (Google account)

6. Update the Gmail Trigger filter with your bank's alert email sender

7. Create a Google Sheet named **Transaction Tracker** with columns:
   `Date | Bank | Merchant | Amount | Type | Category`

8. Replace `YOUR_GOOGLE_SHEET_ID` in the workflow with your actual Sheet ID

9. Activate the workflow — it starts monitoring immediately

---

## 💡 Key Design Decisions

- **AI-powered extraction** — instead of brittle regex patterns, Gemini reads the email naturally and handles varying bank alert formats reliably
- **Strict category list** — the prompt constrains Gemini to a fixed set of categories, keeping the sheet consistent and easy to filter/pivot
- **Merchant name cleanup** — Gemini normalizes raw POS strings into readable merchant names automatically
- **JSON-only output prompt** — the AI is instructed to return raw JSON with no preamble, making parsing reliable and straightforward

---

## ⚠️ Setup Notes

- Replace `YOUR_GOOGLE_SHEET_ID` with your actual Google Sheet ID
- Add multiple sender filters to cover all your banks and credit cards (HDFC, ICICI, Axis, SBI, etc.)
- Works with any bank or credit card that sends email alerts — Gemini automatically identifies the bank from the email content

---

*Part of my automation portfolio. Eliminates 100% of manual expense entry.*
