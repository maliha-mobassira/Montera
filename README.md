<!-- filename: README.md -->

# 💼 Montera – AI Financial Analyst + Personal Finance Tracker

A modern fintech dashboard + AI assistant that helps you **upload invoices/receipts/statements/reports** (PDF or image), **ask questions**, extract structured fields, and generate contextual answers using **Vision + RAG**.  
Includes a built-in **personal finance tracker** (transactions, budgets, goals) backed by SQLite.

---

## 🌐 Live Preview
👉 *(Add your deployed URL here)*  
Example:
- Frontend: `https://YOUR-DEPLOYED-FRONTEND.com`
- API: `https://YOUR-DEPLOYED-API.com/docs`

---

## 📌 Project Overview

Montera is an MVP-ready full-stack app designed to feel like **Bloomberg Terminal + ChatGPT + Stripe**:
- **AI Document Analyzer** for finance docs (business + personal)
- **Reporting Dashboard** (revenue/expense/cashflow/forecast) computed from tracked transactions
- **Personal Finance** workflows (categories → transactions → budgets → goals → analytics)

It’s built to be clean, extensible, and easy to deploy with Docker.

---

## 🛠️ Tech Stack

**Frontend**
- React (Create React App) + TypeScript
- Recharts (charts)
- React Router
- Axios
- Lucide Icons

**Backend**
- FastAPI + Uvicorn
- SQLite (personal finance DB)
- LangChain + Groq (LLM)
- Vision analysis pipeline (Groq vision model)
- RAG + Vector store retrieval (Chroma)

---

## ✨ Key Features

### 🧾 AI Document Analyzer (Business / Finance AI)
- Upload **PDF / JPG / PNG / WEBP**
- Ask questions (summarize, detect unusual expenses, identify risks)
- Returns:
  - AI answer (3–5 sentences)
  - Extracted structured fields (vendor/date/subtotal/tax/total/line items/type)
  - Vision analysis output
  - Supporting context snippets
  - Extracted text snippet

**Endpoint**
- `POST /analyze` (multipart form: `file` + `question`)

### 💳 Personal Finance Tracker (SQLite)
- Categories CRUD: `GET/POST/PUT/DELETE /categories`
- Transactions: `GET/POST/DELETE /transactions`
- Budgets: `GET /budgets`, `PUT /budgets`
- Savings Goals: `GET/POST/DELETE /goals`
- Overview analytics: `GET /personal/overview`

### 📊 Dashboards + Insights
- KPI cards: revenue, expenses, profit margin
- Quarterly trend charts
- Cash-flow table
- Forecast visualization
- Insights derived from:
  - AI extracted fields (vendors/monthly spend/doc types)
  - Stored transactions (income/expense trends)

---

## 🧠 Development Notes

Key design decisions:
- **One unified API** (FastAPI) for both AI workflows and personal finance tracking
- **SQLite** for simple local persistence (good for MVP)
- **RAG + retrieval** for better explanations (“WHY this charge exists”)
- Upload pipeline supports **PDF text extraction** + **vision for image scans**
- UI designed for fintech density: crisp cards, readable tables, dark navy + emerald accents

---

## 🚀 Getting Started

## Option A — Docker (recommended: one command)
### 1) Create project root `.env`
Create `finance-ai-assistant-main/finance-ai-assistant-main/.env`:

```env
GROQ_API_KEY=REPLACE_ME
