⚡ RiyanAgencyBot (agency-agent): Autonomous SRE & Technical Content AI PipelineAn autonomous, serverless multi-agent pipeline that transforms real-time cloud post-mortems, Kubernetes incident retrospectives, and security CVEs into ready-to-post thought-leadership drafts and concise technical radars—delivered directly to Telegram with zero infrastructure overhead.Designed with a 3-agent relay architecture (Scout → Architect → QC Gatekeeper), stateful URL deduplication, and dynamic multi-model LLM fallback.🏗️ Multi-Agent Architecture & Pipeline FlowInstead of dumping raw news feeds, the pipeline operates as an automated 3-stage digital agency running on GitHub Actions cron schedules:flowchart LR
    A["Cron Trigger<br/>GitHub Actions"] --> B["Agent 1: Scout<br/>Tavily Search API"]
    B --> C["Deduplication Engine<br/>seen_news.json State"]
    C --> D["Agent 2: Architect<br/>LinkedIn/X Drafts & Intel Radar"]
    D --> E{"Agent 3: QC Gatekeeper<br/>Score >= 7?"}
    E -- Yes --> F["Multi-Target Delivery<br/>Telegram DM & Channel"]
    E -- No --> G["Silent Discard<br/>Zero Notification Spam"]
    F --> H["State Persistence<br/>Git Auto-Commit"]
    G --> H
🎯 Key Engineering Highlights3-Agent Relay Pipeline (Scout → Architect → QC):Scout: Ingests fresh cloud/Kubernetes incident post-mortems, security CVEs, and AI infrastructure releases via Tavily Search API, automatically stripping tracking parameters and Google redirect wrappers.Solutions & Content Architect: Synthesizes high-impact technical incidents into ready-to-post LinkedIn/X thought-leadership drafts (1-tap copyable in Telegram) alongside a concise technical radar.QC Gatekeeper: Audits generated briefings against raw search sources and scores output quality (1–10) via structured JSON evaluation; suppresses low-signal alerts (score < 7) while still recording seen URLs to prevent reprocessing.Dynamic Model Fallback Resilience: Gracefully discovers and switches across active Gemini models (gemini-3.8-flash, gemini-3.5-flash-lite, gemini-2.5-flash, etc.) with exponential backoff and jitter on quota or deprecation errors.Stateful Ingestion & Zero Noise: Maintains a normalized URL registry (seen_news.json) committed back into version control to guarantee zero duplicate alerts across cron intervals.Dual-Path Broadcast: Concurrently dispatches executive briefings to private Telegram DMs and public community channels.100% Serverless: Runs entirely on GitHub Actions with zero persistent compute or hosting costs.🛠️ Tech StackRuntime: Python 3.10+Orchestration: GitHub Actions Cron WorkflowsSearch & Ingestion: Tavily Search APIMulti-Agent Synthesis & QC: Google GenAI SDK (google-genai)Messaging Delivery: Python Telegram Bot API (pyTelegramBotAPI)State Store: Git-persisted JSON state (seen_news.json)⚙️ Environment ConfigurationConfigure the following secrets in your repository settings (Settings → Secrets and variables → Actions):VariableDescriptionGEMINI_API_KEYGoogle AI Studio API TokenTAVILY_API_KEYTavily Search API TokenTELEGRAM_BOT_TOKENTelegram Bot Token from @BotFather (RiyanAgencyBot)TELEGRAM_CHAT_IDPersonal chat ID for direct executive briefingsTELEGRAM_CHANNEL_IDTarget channel username or ID🚀 Local Execution# Clone the repository
git clone https://github.com/riyankhamdani/Agency-Agent.git
cd Agency-Agent

# Install dependencies
pip install -r requirements.txt

# Run in manual cron mode
python agent.py --cron
