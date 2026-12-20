# 🥛 DairyFlow AI

**Dairy Shop Khata & Sales Assistant** built on an MCP server with n8n.

DairyFlow AI is an AI assistant for a dairy shop selling milk, dahi, desi ghee and makhan. From one chat window, the shop can check rates, record udhaar, save daily sales, answer shop policy questions and do bill calculations, in **Roman Urdu or English**.

> Example: *"Aaj ka summary save karo: milk 100 litre, sale 20000, cash 15000"*

---

## ✨ Features

- 💰 **Product rates** lookup from Google Sheets
- 📄 **Shop policy Q&A** from a PDF (RAG with a vector store)
- 👤 **Customer details** saving (name, phone, address, note)
- 📒 **Udhaar khata** for walk-in customers
- 📊 **Daily summary**: milk received, sales, cash in hand
- 🧮 **Calculator** for bills and balances
- 🔎 **Tavily search** and **Wikipedia** for general information
- 📅 **Google Calendar** and ✉️ **Gmail** for reminders and bills
- 🌐 **Web chat frontend** with service cards

---

## 🏗️ Architecture

```
Frontend (web chat)
      │  POST { chatInput, sessionId }
      ▼
n8n Webhook
      ▼
AI Agent (OpenAI Chat Model + Simple Memory + MCP Client)
      ▼
MCP Server Trigger (all tools)
      ▼
Google Sheets · Vector Store (PDF) · Tavily · Wikipedia · Calendar · Gmail · Calculator
      ▼
Respond to Webhook → { "reply": "..." }
```

**Two n8n workflows:**

1. **MCP Server workflow**: MCP Server Trigger with all tools, plus the PDF loader (Download file → Simple Vector Store).
2. **Agent workflow**: Webhook → AI Agent → Respond to Webhook.

---

## 🧰 MCP Tools

| Tool | Service | Purpose |
|---|---|---|
| `get_rates` | Google Sheets | Read product rates (never guess a price) |
| `search_policy` | Vector Store (RAG) | Answer shop policy questions from the PDF |
| `save_customer` | Google Sheets | Save a new customer's details |
| `add_udhaar` | Google Sheets | Add an udhaar entry for a walk-in customer |
| `get_udhaar` | Google Sheets | Read a customer's udhaar entries |
| `add_daily_summary` | Google Sheets | Save milk received, sales and cash in hand |
| `get_daily_summary` | Google Sheets | Read the daily summary for a date |
| `calculator` | Calculator | Bills, totals, balances |
| `tavily_search` | Tavily | Current market information |
| `wikipedia` | Wikipedia | General background knowledge |
| Calendar / Gmail | Google | Reminders and bills (after confirmation) |

---

## 🗂️ Data Sources

| Source | Type | Content |
|---|---|---|
| **DairyFlow AI** sheet, tab `product rates` | Google Sheet | Product, rate, unit |
| **DairyFlow AI** sheet, tab `daily sales` | Google Sheet | Date, milk received, milk sold, total sales, cash in hand |
| **DairyFlow AI** sheet, tab `udhara khata` | Google Sheet | Date, name, item, quantity, amount, paid, remaining |
| **customer sheet milk** | Google Sheet | Timestamp, name, address, phone, note |
| **Shop Policy PDF** | Unstructured (RAG) | Opening and closing time, delivery, payment, return rules |

---

## 📁 Project Structure

```
dairyflow-ai/
├── README.md
├── frontend/
│   └── index.html
├── workflows/
│   ├── mcp-server-workflow.json
│   └── agent-workflow.json
├── docs/
│   ├── proposal.pdf
│   └── screenshots/
└── .gitignore
```

---

## 🚀 Setup

### 1. Google Sheets
Create the sheets and tabs listed under **Data Sources**. Keep the first row as headings.

### 2. n8n credentials
Add: OpenAI, Google Sheets OAuth2, Google Drive, Gmail, Google Calendar, Tavily.

### 3. MCP Server workflow
1. Import `workflows/mcp-server-workflow.json` (or build it by hand).
2. Name the tools exactly as in the table above and give each a clear description.
3. Click **Execute workflow** once to load the policy PDF into the vector store. Use the **same Memory Key** in both vector store nodes.
4. **Activate** the workflow and copy the MCP Server **Production URL**.

### 4. Agent workflow
1. Import `workflows/agent-workflow.json` (or build it by hand):
   - **Webhook**: POST, path `dairyflow`, Respond: *Using 'Respond to Webhook' Node*, Allowed Origins: `*`
   - **AI Agent**: prompt `{{ $json.body.chatInput }}`
   - **Simple Memory**: session ID `{{ $json.body.sessionId }}`
   - **MCP Client**: endpoint = the MCP Server Production URL
   - **Respond to Webhook**: body `{{ { "reply": $json.output } }}`
2. **Activate** the workflow.

### 5. Frontend
Open `frontend/index.html` and set the webhook URL at the top of the script:

```js
const CHAT_WEBHOOK_URL = "https://YOUR-N8N-URL/webhook/dairyflow";
```

Then open the file in a browser.

---

## 🔌 Webhook API

**Request**
```json
{ "chatInput": "Milk ka rate kya hai?", "sessionId": "test1" }
```

**Response**
```json
{ "reply": "Milk ka rate 220 rupay per litre hai." }
```

**Test with PowerShell**
```powershell
$body = @{ chatInput = "Milk ka rate kya hai?"; sessionId = "test1" } | ConvertTo-Json
Invoke-RestMethod -Uri "YOUR_WEBHOOK_URL" -Method Post -ContentType "application/json" -Body $body
```

---

## 💬 Example Messages

- `Sab rates dikhao`
- `Shop kab band hoti hai?`
- `Naya customer: Ali, phone 0300..., address Rawalpindi`
- `Ali ne 500 ka udhaar liya`
- `Aaj ka summary save karo: milk 100 litre, sale 20000, cash 15000`

---

## ⚠️ Notes

- This version has **no login or access control**. Anyone with the webhook URL can use every tool. Add a PIN check or separate customer and owner agents before using it publicly.
- Never commit API keys, credentials or private sheet links. Remove them from exported workflow JSON files.
- Simple Vector Store lives in memory, so run the PDF loader again after an n8n restart.

---

## 🛣️ Roadmap

- [ ] Monthly khata with per-customer tabs (`add_milk_entry`, `get_customer_khata`, `update_customer_balance`)
- [ ] Month-end bill card
- [ ] Owner and customer separation
- [ ] WhatsApp reminders and PDF receipts

---

## 🧱 Tech Stack

n8n · Model Context Protocol (MCP) · OpenAI · Google Sheets · Vector Store (RAG) · Tavily · HTML / CSS / JavaScript

---

## 👤 Author

**Hamza Ali Malik**
BSCS, PMAS Arid Agriculture University, Rawalpindi
GitHub: [hazmaali9708](https://github.com/hazmaali9708)
