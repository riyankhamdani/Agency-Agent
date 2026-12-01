# ⚡ RiyanAgencyBot (`agency-agent`): Autonomous SRE & Technical Content Pipeline

[![Agency Execution](https://github.com/riyankhamdani/Agency-Agent/actions/workflows/agency.yml/badge.svg)](https://github.com/riyankhamdani/Agency-Agent/actions/workflows/agency.yml)
![Python](https://img.shields.io/badge/python-3.10+-blue.svg)
![License](https://img.shields.io/badge/License-MIT-blue.svg)

An autonomous, serverless multi-agent pipeline engineered to transform real-time cloud post-mortems, Kubernetes incident retrospectives, and security CVEs into ready-to-post thought-leadership drafts and concise technical radars—delivered directly to Telegram with zero infrastructure overhead.

Powered by Google Gemini API (`google-genai` SDK), Tavily Search API, and scheduled GitHub Actions workflows.

---

## 🏗️ Architecture & Pipeline Flow

Instead of dumping raw news feeds, the pipeline operates as an automated 3-stage digital agency running on GitHub Actions cron schedules, deduplicating URLs against git-persisted state, evaluating quality via a semantic gatekeeper, and dispatching curated briefings straight to Telegram.

```mermaid
flowchart LR
    A[Cron Trigger<br/>GitHub Actions] --> B[Agent 1: Scout<br/>Tavily Search API]
    B --> C[Deduplication Engine<br/>seen_news.json State]
    C --> D[Agent 2: Architect<br/>LinkedIn/X Drafts & Radar]
    D --> E{Agent 3: QC Gatekeeper<br/>Score >= 7}
    E -- Yes --> F[Multi-Target Delivery<br/>Telegram DM & Channel]
    E -- No --> G[Silent Discard<br/>Zero Notification Spam]
    F --> H[State Persistence<br/>Git Auto-Commit]
    G --> H
```

---

## 🎯 Key Engineering Highlights

* **3-Agent Relay Pipeline (`Scout → Architect → QC`):**
  * **Scout:** Ingests fresh cloud/Kubernetes incident post-mortems, security CVEs, and AI infrastructure releases via Tavily Search API, stripping tracking parameters and redirect wrappers.
  * **Solutions & Content Architect:** Synthesizes high-impact technical incidents into ready-to-post LinkedIn/X thought-leadership drafts (1-tap copyable) alongside a concise technical radar.
  * **QC Gatekeeper:** Audits generated briefings against raw search sources and scores output quality (`1–10`) via structured JSON evaluation; suppresses low-signal alerts (`score < 7`) while still recording seen URLs to prevent reprocessing.
* **Dynamic Model Fallback Resilience:** Gracefully discovers and switches across active Gemini models (`gemini-2.5-flash`, `gemini-2.5-flash-lite`, etc.) with exponential backoff and jitter on quota or deprecation errors.
* **Stateful Ingestion & Zero Noise:** Maintains a normalized URL registry (`seen_news.json`) committed back into version control to guarantee zero duplicate alerts across cron intervals.
* **Dual-Path Broadcast:** Concurrently dispatches executive briefings to private Telegram DMs and public community channels.
* **100% Serverless:** Runs entirely on GitHub Actions with zero persistent compute or hosting costs.

---

## 🛠️ Tech Stack

* **Runtime:** Python 3.10+
* **Orchestration:** GitHub Actions Cron Workflows
* **Search & Ingestion:** Tavily Search API
* **Multi-Agent Synthesis & QC:** Google GenAI SDK (`google-genai`)
* **Messaging Delivery:** Python Telegram Bot API (`pyTelegramBotAPI`)
* **State Store:** Git-persisted JSON state (`seen_news.json`)

---

## ⚙️ Environment Configuration

Configure the following secrets in your repository settings (**Settings → Secrets and variables → Actions**):

| Variable | Description |
| :--- | :--- |
| `GEMINI_API_KEY` | Google AI Studio API Token |
| `TAVILY_API_KEY` | Tavily Search API Token |
| `TELEGRAM_BOT_TOKEN` | Telegram Bot Token from `@BotFather` (`RiyanAgencyBot`) |
| `TELEGRAM_CHAT_ID` | Personal chat ID for direct executive briefings |
| `TELEGRAM_CHANNEL_ID` | Target channel username or ID |

---

## 🚀 Local Execution

```bash
# Clone the repository
git clone [https://github.com/riyankhamdani/Agency-Agent.git](https://github.com/riyankhamdani/Agency-Agent.git)
cd Agency-Agent

# Install dependencies
pip install -r requirements.txt

# Run in manual cron mode
python agent.py --cron
```
