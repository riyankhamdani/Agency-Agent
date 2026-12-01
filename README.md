⚡ RiyanAgencyBot (agency-agent): Autonomous SRE & Technical Content AI Pipeline

An autonomous, serverless multi-agent pipeline that transforms real-time cloud post-mortems, Kubernetes incident retrospectives, and security CVEs into ready-to-post thought-leadership drafts and concise technical radars—delivered directly to Telegram with zero infrastructure overhead.

Designed with a 3-agent relay architecture (Scout → Architect → QC Gatekeeper), stateful URL deduplication, and dynamic multi-model LLM fallback.

🏗️ Multi-Agent Architecture & Pipeline Flow

Instead of dumping raw news feeds, the pipeline operates as an automated 3-stage digital agency running on GitHub Actions cron schedules:

flowchart LR
    A[Cron Trigger - GitHub Actions] --> B[Agent 1: Scout - Tavily API]
    B --> C[Deduplication - seen_news.json]
    C --> D[Agent 2: Architect - Drafts & Radar]
    D --> E{Agent 3: QC Score >= 7?}
    E -- Yes --> F[Telegram DM & Channel]
    E -- No --> G[Silent Discard]
    F --> H[Git Auto-Commit]
    G --> H


🎯 Key Engineering Highlights

3-Agent Relay Pipeline (Scout → Architect → QC):

Scout: Ingests fresh cloud/Kubernetes incident post-mortems, security CVEs, and AI infrastructure releases via Tavily Search API, automatically stripping tracking parameters and Google redirect wrappers.

Solutions & Content Architect: Synthesizes high-impact technical incidents into ready-to-post LinkedIn/X thought-leadership drafts (1-tap copyable in Telegram) alongside a concise technical radar.

QC Gatekeeper: Audits generated briefings against raw search sources and scores output quality (1–10) via structured JSON evaluation; suppresses low-signal alerts (score < 7) while still recording seen URLs to prevent reprocessing.

Dynamic Model Fallback Resilience: Gracefully discovers and switches across active Gemini models (gemini-3.8-flash, gemini-3.5-flash-lite, gemini-2.5-flash, etc.) with exponential backoff and jitter on quota or deprecation errors.

Stateful Ingestion & Zero Noise: Maintains a normalized URL registry (seen_news.json) committed back into version control to guarantee zero duplicate alerts across cron intervals.

Dual-Path Broadcast: Concurrently dispatches executive briefings to private Telegram DMs and public community channels.

100% Serverless: Runs entirely on GitHub Actions with zero persistent compute or hosting costs.

🛠️ Tech Stack

Runtime: Python 3.10+

Orchestration: GitHub Actions Cron Workflows

Search & Ingestion: Tavily Search API

Multi-Agent Synthesis & QC: Google GenAI SDK (google-genai)

Messaging Delivery: Python Telegram Bot API (pyTelegramBotAPI)

State Store: Git-persisted JSON state (seen_news.json)

⚙️ Environment Configuration

Configure the following secrets in your repository settings (Settings → Secrets and variables → Actions):

Variable

Description

GEMINI_API_KEY

Google AI Studio API Token

TAVILY_API_KEY

Tavily Search API Token

TELEGRAM_BOT_TOKEN

Telegram Bot Token from @BotFather (RiyanAgencyBot)

TELEGRAM_CHAT_ID

Personal chat ID for direct executive briefings

TELEGRAM_CHANNEL_ID

Target channel username or ID

🚀 Local Execution

# Clone the repository
git clone https://github.com/riyankhamdani/Agency-Agent.git
cd Agency-Agent

# Install dependencies
pip install -r requirements.txt

# Run in manual cron mode
python agent.py --cron
