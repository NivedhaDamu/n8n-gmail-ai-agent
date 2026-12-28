# 📧 Gmail AI Agent using n8n

An AI-powered email summarisation workflow built using **n8n**, **Gmail API**, and **OpenAI**.

---

## 📌 Project Overview

This project automates unread email summarisation using an AI Agent in n8n.

It automatically fetches the latest five unread Gmail messages, generates individual AI summaries, combines them, and sends a single consolidated summary email to the user's Gmail inbox.

## 🔄 Workflow Architecture

```text
Manual Trigger
      ↓
Gmail – Get Many
      ↓
AI Agent ← OpenAI Chat Model
      ↓
Aggregate
      ↓
Gmail – Send
```

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Gmail API | Email integration |
| Google Cloud OAuth 2.0 | Authentication |
| OpenAI Chat Model | AI-powered summarisation |

## ✨ Key Features

- Fetches the latest five unread emails.
- Extracts sender, subject, and email preview.
- Generates individual one-line summaries using AI.
- Limits each summary to a maximum of 20 words.
- Combines all summaries into a single message.
- Sends a consolidated summary email to the user's Gmail inbox.

## ⚙️ Workflow Steps

1. **Manual Trigger:** Starts the workflow on demand.
2. **Gmail – Get Many:** Retrieves the latest five unread emails.
3. **AI Agent:** Generates a one-line summary for each email using the connected OpenAI Chat Model.
4. **Aggregate:** Combines the five individual summaries into one output.
5. **Gmail – Send:** Sends all five summaries in a single email.

## 📂 Project Structure

```text
n8n-gmail-ai-agent/
│
├── README.md
└── Unread_Email_Summariser.json
```

## 📄 Workflow File

`Unread_Email_Summariser.json`

The exported n8n workflow JSON is included in this repository.

## ✅ Execution Result

Successfully tested the workflow and received one email containing the summaries of unread messages.

## 🎯 Learning Outcomes

- Gmail OAuth integration with n8n.
- Working with AI Agent and Chat Model nodes.
- Processing multiple items in n8n.
- Using Aggregate to combine multiple outputs.
- Automating email delivery using Gmail.

---
