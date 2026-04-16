# 💬 AI Facebook Chat Agent Automation — n8n + Gemini AI

> Your Facebook inbox, answered 24/7 by an AI that actually understands context.

[![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logoColor=white)](https://n8n.io)
[![Gemini](https://img.shields.io/badge/Gemini_AI-4285F4?style=flat-square&logo=google&logoColor=white)](https://gemini.google.com)
[![Webhooks](https://img.shields.io/badge/Webhooks-FF6B35?style=flat-square&logoColor=white)]()

---

## How It Works

```
Incoming Facebook Message
          ↓
   Webhook Capture (n8n)
          ↓
Retrieve Conversation Memory
          ↓
  AI Processing (Gemini AI)
          ↓
 Generate Context-Aware Reply
          ↓
  Send via API + Update Memory
```

---

## ⚙️ Key Features

- Real-time message capture via webhooks
- Google Gemini AI for intelligent, human-like responses
- Conversation memory for multi-turn context awareness
- Handles wide range of customer queries automatically
- Scalable — processes unlimited simultaneous conversations
- No manual monitoring required

---

## 📈 Impact

| 24/7 | <1s | ∞ |
|:---:|:---:|:---:|
| Automated support | Response time | Simultaneous chats |

---

## 🛠️ Stack

| Tool | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Google Gemini AI | NLP and response generation |
| Webhooks | Real-time message capture |
| Simple Memory | Conversation context management |
| HTTP / API Request | Response delivery |

---

## 🚀 Setup

1. Import the n8n workflow JSON (see `/workflow`)
2. Connect your Facebook Page via webhook
3. Configure your Google Gemini API key
4. Set up the Simple Memory node
5. Activate and test with a sample message

---

<div align="center">

Built by [Macky Ibanez](https://www.linkedin.com/in/mackyibanez) — Workflow Automation & AI Integration Specialist
📬 mackyknowsai@gmail.com · Davao, Philippines

</div>
