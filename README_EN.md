# 🚀 Telegram AI Daily Summary Bot & Infographic Generator

<p align="left">
  <a href="README.md"><img src="https://img.shields.io/badge/Espa%C3%B1ol-Switch-blue?style=flat&logo=googletranslate&logoColor=white" height="20" alt="Cambiar a Español" /></a>
  &nbsp;
  <a href="README_EN.md"><img src="https://img.shields.io/badge/English-Active-orange?style=flat&logo=readme&logoColor=white" height="20" alt="Active English Version" /></a>
  &nbsp;
  <img src="https://img.shields.io/badge/python-3.11+-blue.svg?style=flat&logo=python&logoColor=white" height="20" alt="Python Version" />
  &nbsp;
  <a href="https://github.com/solari21/telegram-ai-summary-template/releases/tag/v0.4.4"><img src="https://img.shields.io/badge/release-v0.4.4-blue.svg?style=flat&logo=github" height="20" alt="Release v0.4.4" /></a>
  &nbsp;
  <img src="https://img.shields.io/badge/REA%20MCP-Web%20Stability-success?style=flat&logo=shield&logoColor=white" height="20" alt="REA MCP Web Stability" />
  &nbsp;
  <img src="https://img.shields.io/badge/automation-GitHub_Actions-2088FF.svg?style=flat&logo=github-actions&logoColor=white" height="20" alt="GitHub Actions" />
  &nbsp;
  <img src="https://img.shields.io/badge/License-MIT-yellow.svg?style=flat" height="20" alt="License MIT" />
</p>

> **Transform active Telegram groups and gaming communities into visually stunning dark-mode infographics with humorous AI-generated daily recaps. Available as both an automated Serverless Template and an installable Python CLI package.**

---

## 📸 Infographic Preview

Real sample of the high-definition infographic automatically rendered by this bot:

<p align="center">
  <img src="assets/demo_summary.png" alt="Demo Infographic Telegram AI Daily Summary" width="700">
</p>

---

## ✨ Key Features

- ⚡ **100% Serverless & Free**: Runs via scheduled crons on GitHub Actions. Zero VPS, zero hosting costs, and zero servers running 24/7.
- 📅 **Triple Execution Mode**:
  1. **Slot-Based Summaries**: Morning (07:00), Midday (14:30), and Evening (22:00) with dynamic subtitles and fixed inspection windows.
  2. **Full-Day Summary**: Midnight recap covering 24 full hours (00:00 to 23:59).
  3. **On-Demand Manual Trigger**: Dispatch anytime from GitHub Actions or CLI with custom relative hours (e.g., 2, 4, 8, 12, 24, 48) and titles.
- 🧠 **7-Model Active AI Cascade with Exponential Backoff**: Built for **Google Gemini 3.8 Flash**, with automated retries (3s / 6s backoff) and graceful fallback to `gemini-3.7-flash`, `gemini-3.6-flash`, `gemini-3.5-flash`, `gemini-3.5-flash-lite`, `gemini-3-flash-preview`, and `gemini-flash-lite-latest` during server traffic spikes (503 / 500 / 429).
- 🎨 **Web Stability & Razor-Sharp Rendering (REA MCP Integration)**: Custom Jinja2 HTML5/CSS3 template rendered with Playwright Chromium at 2x Retina scale. Integrates **REA MCP** web execution stabilization (`document.fonts.ready` & double `requestAnimationFrame`), preventing layout shifts and pixelated font fallbacks.
- 🔐 **Zero-Leak Architecture**: Uses Telethon `StringSession` and encrypted GitHub Actions Secrets. No SQLite session database files on disk.
- 🕒 **Smart Timezone Detection**: Automatically calculates inspection windows and converts timestamps to your local timezone (e.g., `Europe/Madrid`).
- 🛠️ **Open, Reusable Template**: Zero private tokens, chat IDs, or messages hardcoded. Ready to clone, configure, and deploy in under 5 minutes.

---

## 🏛️ System Architecture & Workflow

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/architecture-light.svg">
    <img alt="Telegram AI Daily Summary Architecture & Flow" src="assets/architecture.svg" width="950">
  </picture>
</p>

---

## 📅 GitHub Actions Automation Modes

The template includes **3 production-ready workflows**:

### 1. Slot-Based Digest (`daily_summary.yml`)
Runs automatically 3 times a day on offset minutes (`:02` and `:32`) to avoid GitHub Actions runner queue congestion on the hour:
* **07:00 Local** (06:02 UTC Winter CET / 05:02 UTC Summer CEST): Fixed window **22:00 (yesterday) to 07:00 (today)**.
* **14:30 Local** (13:32 UTC Winter CET / 12:32 UTC Summer CEST): Fixed window **07:00 to 14:30 (today)**.
* **22:00 Local** (21:02 UTC Winter CET / 20:02 UTC Summer CEST): Fixed window **14:30 to 22:00 (today)**.

### 2. Full 24-Hour Day Digest (`full_day_summary.yml`)
* Dispatches every night at **23:58 Madrid** (21:58 UTC).
* Gathers **the entire day (00:00:00 to 23:59:59)** and generates the complete daily debrief.

### 3. On-Demand Manual Trigger (`manual_summary.yml`)
* Interactive generation via the GitHub Actions tab, selecting hours to inspect and an optional custom title.

---

## ⚡ Ecosystem Updates & Pre-Release Security (v0.4.4)

Documentation sync with `v1.2.4` in `reconectados-summary-bot` and the companion local **MCP Telegram** ecosystem (keeping **zero extra dependencies** in GitHub Actions and the CLI package):

* 🎙️ **ElevenLabs Voice Integration & Free Local Tier (0 €)** *(local `MCP Telegram` server)*:
  - `telegram_stage_voice_for_elevenlabs`: stages voice notes via NTFS hardlink to `MCP ElevenLabs` for diarized `speech_to_text` or `isolate_audio`.
  - `telegram_list_elevenlabs_audio`: lists audio assets in `elevenlabs_io/inbox` and `elevenlabs_io/outbox`.
  - `telegram_transcribe_voice_local`: **free offline transcription** via local Whisper (`.ogg`, `.oga`, `.opus`, `.mp3`, `.wav`, `.m4a`) with `.json`/`.srt` export.
  - `telegram_generate_voice_reply_local`: free MP3 voice replies via Edge TTS (`es-ES-AlvaroNeural` or custom voices) exported to `outbox/` ready for `telegram_send_file`.
* 🛡️ **Pre-Release Security Audit (`strix-security-audit`)**: Dual workflow without local Docker (static `verify_ast_clean.py` + `Obscura`/`REA` on Windows; full Strix optional on GitHub Actions `ubuntu-latest`).
* 🔬 **Local REA MCP Synergies**: Companion reference to `telegram_audit_session`, `telegram_inspect_file`, and `telegram_decompile_sticker` alongside `card_renderer.py` web stability.

### Prior Milestones (v0.4.3)

Synchronized with production (`v1.2.3` in `reconectados-summary-bot`):

* ⏱️ **Preventing Duplicate Cron Runs (`cron-job.org` vs `schedule`)**: Explicitly documented in `daily_summary.yml` and `full_day_summary.yml` that when using an external scheduler (`cron-job.org` via `repository_dispatch`), you should remove or comment out `on: schedule:` to prevent duplicate digests delayed 3–9+ hours by GitHub Actions' free-tier cron queue.

### Prior Milestones (v0.4.2)

This patch release hardens GitHub Actions workflows against upstream Playwright PyPI upgrades (`Executable doesn't exist` when restoring stale Chromium browser caches):

* 🔍 **Playwright-Versioned Cache Key**: Every workflow (`daily_summary.yml`, `full_day_summary.yml`, `manual_summary.yml`) dynamically detects the installed Playwright version (`playwright --version`) and embeds it in the `actions/cache@v4` key, automatically invalidating stale caches whenever PyPI ships a newer Playwright release even if `requirements.txt` is unchanged.
* 🛡️ **Self-Healing Chromium Verification**: Removed the conditional skip on `cache-hit == 'true'`; `playwright install --with-deps chromium` now runs unconditionally after cache restore (instant no-op when the matching revision exists, self-healing if missing or incomplete).

### Prior Milestones (v0.4.1)

This update resolves type mismatch errors (`AttributeError: 'list' object has no attribute 'get'`) caused when fallback LLM models return JSON arrays:

* 🛡️ **Enforced `responseSchema` in Gemini API**: Added OpenAPI 3.0 schema to ensure Gemini models output a strictly typed root object.
* 🧩 **Universal Defensive Normalization (`normalize_summary_data`)**: Automatically standardizes any LLM output format (direct dict, wrapped list, or bare section list) across generation and rendering.
* 🚀 **Refreshed Model Cascade**: Integrated `gemini-3.7-flash`, `gemini-3.6-flash`, `gemini-3-flash-preview`, and `gemini-flash-lite-latest`, removing 404 endpoints and tuning failover timeouts to 40s.

### Prior Milestones (v0.4.0)
This update brings critical production-tested stability and performance enhancements:

* 🎯 **Direct MTProto Navigation with `offset_date`**: Telethon navigates directly to the trailing edge of each clock window without downloading subsequent group messages. This neutralizes iteration quota exhaustion (`limit=400`) and guarantees digests finish in ~1 second.
* 🚀 **CI/CD Acceleration via Playwright Caching**: Integrated `actions/cache@v4` on `~/.cache/ms-playwright` along with an extended `timeout-minutes: 20`. Chromium browser setup time on GitHub Actions drops from ~8 minutes to seconds.
* 🕒 **European Winter Time (CET UTC+1) Parity**: Scheduled crons aligned with European winter hours (`06:02 UTC`, `13:32 UTC`, `21:02 UTC`) and slot parser adapted for automatic seasonal transitions.
* ⏱️ **Dynamic Horizon Clamping**: When triggered interactively before slot completion, the upper boundary clamps to `now`, enabling instant manual testing without empty responses.
* 🛡️ **Guaranteed Delivery (Quiet Edition Fallback)**: In windows with zero group activity, the bot renders and dispatches an official "Quiet Edition / All Clear" card rather than exiting silently.

---

## 🚀 3-Step Quick Deployment

### 1. Click "Use this template"
Create your own private or public repository from this template on GitHub.

### 2. Configure Repository Secrets
In your GitHub repository, navigate to **Settings > Secrets and variables > Actions** and add:
- `TELEGRAM_API_ID`: Your Telegram API ID (from https://my.telegram.org).
- `TELEGRAM_API_HASH`: Your Telegram API Hash.
- `TELEGRAM_STRING_SESSION`: The Telethon string session (generate it using `python tools/generate_string_session.py`).
- `TELEGRAM_CHAT_ID`: The ID of the Telegram group to summarize (e.g., `-1001234567890`).
- `TELEGRAM_SEND_TO`: `me` (for Saved Messages) or the numeric ID of the recipient channel/group.
- `GEMINI_API_KEY`: Your Google AI Studio API Key (free tier supported).

### 3. Ready to Go!
Your workflows will trigger on schedule or whenever launched manually.

---

## 📦 Python CLI Package Usage

You can also install and run this project as a standard Python CLI tool:

```bash
pip install .
telegram-ai-summary demo  # Generates a demo infographic without requiring credentials
```

---

## 🛡️ Credits & Acknowledgments

- **REA MCP (`rea-agents@6.7.0`)**: Web execution analysis, static audit patterns, and typography stabilization.
- **ElevenLabs MCP**: Voice integration in the companion local `MCP Telegram` ecosystem (NTFS bridge for `speech_to_text` / `isolate_audio` and free 0 € local tier powered by offline Whisper and Edge TTS).
- **Google Gemini**: Active 7-model cascade (`gemini-3.8-flash`, `gemini-3.7-flash`, `gemini-3.6-flash`, `gemini-3.5-flash`, `gemini-3.5-flash-lite`, `gemini-3-flash-preview`, `gemini-flash-lite-latest`) for conversational synthesis and comedic tone analysis.
- **Telethon**: Asynchronous MTProto Telegram client.
- **Playwright**: High-resolution headless Chromium rendering engine.

---

## 📋 Project Management & Roadmap

- 📌 **GitHub Projects V2 Kanban Board**: [Telegram AI Digest Roadmap](https://github.com/users/solari21/projects/1)
- 📝 **Milestone Checklist**: [TODO.md](TODO.md)

---

## 📄 License

Published under the [MIT License](LICENSE).
