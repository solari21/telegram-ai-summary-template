# 📋 Project Status & Roadmap (TODO & Milestones)

Living tracking document for the implementation status, verified production milestones, and upcoming roadmap for **Telegram AI Summary Bot Template**.

---

## ✅ Completed Milestones (100% Production Ready & Tested)

### 1. Companion Local Ecosystem Docs & Pre-Release Security (v0.4.4)
- [x] **Companion Local `MCP Telegram` Capabilities**: Documented ElevenLabs voice bridge (`telegram_stage_voice_for_elevenlabs`, `telegram_list_elevenlabs_audio`), free offline Whisper STT (`telegram_transcribe_voice_local`), free Edge TTS replies (`telegram_generate_voice_reply_local`), and local REA synergies with zero extra CI/CLI dependencies.
- [x] **Pre-Release Security Audit (`strix-security-audit`)**: Dual workflow without local Docker (`verify_ast_clean.py` + `Obscura`/`REA` on Windows; full Strix optional on `ubuntu-latest`).
- [x] **CLI Demo Docs Fix & Official Release v0.4.4**: Verified `telegram-ai-summary demo` subcommand and published wheel/sdist packages.

### 2. Anti-Duplication Cloud Scheduling Guidance (v0.4.3)
- [x] **Anti-duplication warnings (`cron-job.org` vs `schedule`)**: Documented in workflows and READMEs to disable `on: schedule:` when using `cron-job.org` (`repository_dispatch`) to avoid 3–9h delayed duplicate runs.
- [x] **Official GitHub Release v0.4.3**: Published release with compiled wheel and source distributions.

### 3. Versioned Playwright Cache & CI/CD Self-Healing (v0.4.2)
- [x] **Dynamic Playwright version detection**: Extracts `playwright --version` into `GITHUB_OUTPUT` prior to cache lookup.
- [x] **Versioned `actions/cache@v4` key**: Embeds `${{ steps.playwright-version.outputs.version }}` in the `~/.cache/ms-playwright` cache key.
- [x] **Unconditional self-healing install**: Runs `playwright install --with-deps chromium` after cache restore.
- [x] **Official GitHub Release v0.4.2**: Published release with compiled wheel and source distributions.

### 4. Structured Outputs & Anti-Crash Resilience (v0.4.1)
- [x] **Enforced `responseSchema` in Gemini API**: Strict OpenAPI 3.0 schema ensuring root dictionary structure.
- [x] **Defensive Normalization Pipeline (`normalize_summary_data`)**: Handles wrapped arrays, section lists, or direct dicts across generation and rendering.
- [x] **Refreshed Model Cascade (7 active models)**: `gemini-3.8-flash`, `gemini-3.7-flash`, `gemini-3.6-flash`, `gemini-3.5-flash`, `gemini-3.5-flash-lite`, `gemini-3-flash-preview`, and `gemini-flash-lite-latest`.
- [x] **Failover Timeout Optimization (40s)** and **Official GitHub Release v0.4.1**.

### 5. Time Slot Resilience, Playwright Caching & CET Parity (v0.4.0)
- [x] **Direct MTProto Navigation (`offset_date`)**, **Dynamic Horizon Clamping**, and **Quiet Edition Fallback**.
- [x] **Playwright CI/CD Caching** (`actions/cache@v4`, `timeout-minutes: 20`) and **Winter CET Timezone Alignment**.
- [x] **Official GitHub Release v0.4.0**: Published with updated wheel and source distributions.

### 6. REA MCP Web Stability & Typography Engine (v0.3.0)
- [x] **REA MCP Integration (`rea-agents@6.7.0`)**: `document.fonts.ready`, double `requestAnimationFrame`, bounding box validation, and `pageerror` audit logging.
- [x] **Official GitHub Release v0.3.0**: Published with updated wheel and source distributions.

### 7. Telegram MTProto Data Fetcher
- [x] **Native MTProto client via Telethon & StringSession**, timezone normalization (`Europe/Madrid`), fixed clock windows, and Midnight Boundary Resilience.

### 8. AI Digest Engine (Google Gemini)
- [x] **7-Model Active Resilience Cascade** (1:1 with `src/telegram_ai_summary/summary_generator.py`):
  1. `gemini-3.8-flash` (Primary).
  2. `gemini-3.7-flash` (Fallback 1).
  3. `gemini-3.6-flash` (Fallback 2).
  4. `gemini-3.5-flash` (Fallback 3).
  5. `gemini-3.5-flash-lite` (Fallback 4).
  6. `gemini-3-flash-preview` (Fallback 5).
  7. `gemini-flash-lite-latest` (Ultimate continuity fallback).
- [x] **Exponential backoff retries**, contextual subtitles, and custom titles support.

### 9. Visual Infographic Rendering, Workflows & Packaging
- [x] **HTML/CSS dark mode gamer card**, Retina x2 Playwright Chromium renderer, and automated Telegram delivery.
- [x] **Triple workflow architecture**: `daily_summary.yml`, `full_day_summary.yml`, `manual_summary.yml` with `cron-job.org` `repository_dispatch` compatibility and template-safe secrets guard.
- [x] **Node 24 actions upgrade**, decoupled `.github/scripts/resolve_version.py`, editable `src/` CLI layout (`telegram-ai-summary demo`), and strict bilingual parity.
- [x] **Editorial Architecture Diagram (`diagram-design`)**: Dark/light/universal SVGs and Retina @2x PNGs embedded with `<picture>`.
