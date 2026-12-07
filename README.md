# GrowSell AI

**Know your real profit. Stop losing money on returns.**

An AI agent for online sellers. Built around Meesho payment-report workflows; the calculations can be configured for different products and prices. It reads a Meesho Payments report, shows the profit the seller really keeps, finds where returns and cancelled orders cost money, and tells the seller what to fix first.

**Live demo:** https://growsell-ai-k5lp.onrender.com
(Seller tools are password protected. The free Render plan sleeps when idle, so the first load can take 30–50 seconds.)

![Home](docs/home.png)

---

## The problem

A marketplace dashboard shows **sales**. It does not show what a seller actually keeps after cancelled orders, RTO (orders returned before delivery), return charges, damaged products, shipping, fees and ads.

Illustrative example (use demo data or your own anonymized figures; no personal seller report is published here):

| | |
|---|---|
| Sales on the dashboard | Example value |
| Cancelled and returned orders | Example deduction |
| Product cost, shipping and platform fees | Example deduction |
| Return loss | Example deduction |
| Ads, net of claims | Example adjustment |
| **Net profit** | **Calculated from the uploaded report and seller-entered costs** |

The app derives order counts, return rates and platform charges from the uploaded report. Values vary by seller and reporting period.

## What it does

- **Upload My Data**: upload the Meesho Payments report (`.xlsx`) and enter your cost per piece: one cost for all products, or a different cost for each product. Every page then shows the seller's own numbers.
- **Profit Calculator**: a waterfall from dashboard sales to real profit, a "reality check", and a sortable, searchable product table with CSV download.
- **Return Loss Analyzer**: loss split into RTO loss, return charges and damaged products, per product.
- **AI Advisor**: an agent that checks the numbers with its own tools, finds the biggest problem, estimates savings and saves a to-do list the seller can tick off.
- **Return Insights (GST)**: optional page for the GST sales report, GST sales return report and the returns CSV (return rate by state, RTO vs customer returns, reasons).
- Light and dark mode, Indian rupee formatting (₹1,34,500), password-protected seller tools.
- With no upload, the app shows **demo data** (the screenshots below use it).

| Upload | Profit Calculator |
|---|---|
| ![Upload](docs/upload.png) | ![Profit](docs/profit.png) |
| **Return Loss Analyzer** | **AI Advisor** |
| ![Returns](docs/returns.png) | ![Advisor](docs/advisor.png) |

## How it works

```mermaid
flowchart TD
    U[Seller uploads .xlsx] --> UI[Streamlit upload page]
    UI --> P[meesho_payments.py<br/>Pandas read_excel + report parsing]
    P --> DS[data_store.py<br/>normalized rows and seller-entered costs<br/>held in application memory]
    DS --> C[calculations.py<br/>deterministic Python profit and return-loss functions]
    C --> V[Streamlit views<br/>Profit Calculator and Return Loss Analyzer]

    UI --> A[agent.py<br/>Groq tool-calling loop]
    A <--> L[Groq LLM]
    A --> T[Python tool functions]
    T --> C
    T --> DB[(SQLite<br/>saved action items and app data)]
    L --> R[AI Advisor report]
    R --> UI
```

The upload path is deterministic: `pandas.read_excel` parses the workbook, `meesho_payments.py` normalizes order and settlement fields, and `data_store.py` keeps the current seller data in memory. The Streamlit pages call the Python calculation layer for totals and product-level breakdowns.

The AI Advisor follows a separate tool-calling loop. Groq chooses from the registered tools in `agent.py`; those tool functions call the same Python calculation functions and return structured results to the model. The agent can also save action items through the SQLite-backed database. The model explains the returned figures; it does not compute the financial totals.

**Python does all the money maths. The AI never calculates.** The agent calls tools (`get_profit_summary`, `get_profit_by_product`, `get_return_loss_by_product`, `simulate_return_reduction`, `save_action_item`), reads the numbers they return, and writes the advice. The agent is limited to 8 steps and tool errors are sent back to the model instead of crashing it.

How each order is counted (from the Payments report):

- **Delivered:** sale amount − everything Meesho deducted (shipping, TCS, TDS) − product cost.
- **RTO:** Meesho charges nothing, but the product is counted as lost.
- **Customer return:** the return charge recorded in the uploaded report plus the lost product.
- **Net profit** = delivered profit − return loss − ads + claims and compensation.

## Architecture at a glance

- **Parsing:** Pandas reads the uploaded Excel workbook; the parser extracts order payments, settlement amounts and ad deductions.
- **Calculation:** plain Python functions calculate delivered profit, RTO/customer-return losses, product summaries and estimated return-reduction savings.
- **Agent:** the Groq model requests tools; Python runs each tool and returns structured results. The loop has an 8-step limit.
- **Presentation and persistence:** Streamlit presents seller-facing pages, while SQLite stores demo/application records and saved action items. Uploaded seller data is kept in memory for the current app session.

## Tech stack

Python · Streamlit · pandas · openpyxl · SQLite · Groq API (`openai/gpt-oss-20b`) · Render (hosting) · uv (dependencies)

## Project structure

```
app.py                  Streamlit entry point: navigation, theme, sidebar
auth.py                 Seller login (password from environment)
ui.py                   Shared UI: cards, charts, tables, styling
db.py                   SQLite tables and demo data
data_store.py           Holds the uploaded data in memory only
meesho_payments.py      Reads the Meesho Payments report
real_reports.py         Reads the GST reports and returns CSV
calculations.py         Profit and return-loss maths
agent.py                The AI agent: tools and loop
views/                  Pages: home, upload, profit, returns, advisor, real_data
src/                    Logger and custom exception helpers
assets/logo.svg         Logo
.streamlit/config.toml  Streamlit settings
requirements.txt        Dependencies for Render
docs/                   Screenshots
```

## Run it locally

1. Install [uv](https://docs.astral.sh/uv/) and clone the repo.
2. Create a `.env` file in the project folder:
   ```
   GROQ_API_KEY=your_groq_key
   SELLER_PASSWORD=choose_a_password
   # Optional: exact store prefix before "|" in exported product titles
   MEESHO_SELLER_PREFIX=
   ```
3. Install and run:
   ```
   uv sync
   uv run streamlit run app.py
   ```
4. Open http://localhost:8501, sign in with your password, open **Upload My Data** and upload your Payments report.

## Deploy on Render (free)

1. Push the repo to GitHub and create a **Web Service** on [Render](https://render.com) from it.
2. Settings:
   - Build command: `pip install -r requirements.txt`
   - Start command: `streamlit run app.py --server.port $PORT --server.address 0.0.0.0 --server.headless true`
   - Instance type: Free
3. Environment variables: `GROQ_API_KEY`, `SELLER_PASSWORD`, `PYTHON_VERSION` = `3.12.7`. Add `MEESHO_SELLER_PREFIX` only when your exported product titles start with a known store label followed by `|`.

## Privacy

- The uploaded file is read **in memory only**. It is never written to disk or to GitHub, and "Clear my data" removes it.
- The tool keeps one seller's data at a time (it is built for a single seller, not many users at once). A restart, including Render's sleep, clears it.
- Never commit real reports. They contain the seller's name, email and GSTIN. `.env`, `*.csv`, `*.xlsx`, the database and logs are git-ignored.

## Assumptions and limits

- Product cost is entered by the seller, because Meesho files do not contain it. It works with different products and prices; enter your own costs when testing. The starting cost is zero rather than a seller-specific preset. The app requires a positive default cost before showing real-report profit calculations; you can then override individual SKU costs, including setting a genuinely zero-cost SKU to zero.
- Every returned product (RTO and customer return) is counted as lost. This is a cautious assumption: a product that comes back in good condition could be sold again.
- Insights are based on the reporting period in the uploaded file.
- The AI's saving estimates use percentage reductions (for example, "return loss falls by 30%"). They are assumptions, not predictions.
- The demo data shown without an upload is sample data, not a real shop.

## Roadmap

- Save history so a seller can track progress month by month.
- Support more than one seller.
- Reminder message drafts that the seller approves before sending.

## Author

Chandraprakash Prajapat
