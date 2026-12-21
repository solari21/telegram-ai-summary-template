# 📋 Project Status & Roadmap (TODO & Milestones)

Living tracking document for the implementation status, verified production milestones, and upcoming roadmap for **Telegram AI Summary Bot Template**.

---

## ✅ Completed Milestones (100% Production Ready & Tested)

### 0. Versioned Playwright Cache & CI/CD Self-Healing (v0.4.2)
- [x] **Dynamic Playwright version detection**: Extracts the installed Playwright version (`playwright --version`) into `GITHUB_OUTPUT` prior to cache lookup.
- [x] **Versioned `actions/cache@v4` key**: Embeds `${{ steps.playwright-version.outputs.version }}` in the `~/.cache/ms-playwright` cache key, auto-invalidating stale browser caches whenever Playwright updates on PyPI.
- [x] **Unconditional self-healing install**: Runs `playwright install --with-deps chromium` after cache restore (no-op when matching binary is present, auto-downloads if missing).
- [x] **Official GitHub Release v0.4.2**: Published release with compiled wheel and source distributions.

### 1. Structured Outputs & Anti-Crash Resilience (v0.4.1)
- [x] **Enforced `responseSchema` in Gemini API**: Configured strict OpenAPI 3.0 schema to ensure root dictionary structure from Google Gemini models.
- [x] **Defensive Normalization Pipeline (`normalize_summary_data`)**: Built-in support for wrapped arrays, section lists, or direct dicts across generation and card rendering.
- [x] **Refreshed Model Cascade**: Added `gemini-3.7-flash`, `gemini-3.6-flash`, `gemini-3-flash-preview`, and `gemini-flash-lite-latest`, pruning obsolete endpoints.
- [x] **Failover Timeout Optimization**: Set to 40s for fast candidate switching during Google Gemini API traffic spikes.
- [x] **Official GitHub Release v0.4.1**: Published release with compiled wheel and source distributions.

### 2. Time Slot Resilience, Playwright Caching & CET Parity (v0.4.0)
- [x] **Direct MTProto Navigation (`offset_date`)**: Telethon jumps directly to the trailing edge of each clock window without discarding recent intermediate messages, preventing quota exhaustion.
- [x] **Dynamic Horizon Clamping**: Auto-clamps the end time to `now` for interactive or manual triggers executed before slot completion.
- [x] **Guaranteed Delivery (Quiet Edition Fallback)**: Eliminates silent exits when zero messages are found; automatically renders and dispatches an official "Quiet Edition" infographic card.
- [x] **Playwright CI/CD Caching**: Integrates `actions/cache@v4` on `~/.cache/ms-playwright` and increases job timeout to 20 minutes, slashing browser setup from 8 minutes to seconds.
- [x] **Winter CET Timezone Alignment**: Harmonizes cron schedules (`06:02 UTC`, `13:32 UTC`, `21:02 UTC`, `22:58 UTC`) and slot parsers for European winter time (UTC+1).
- [x] **Official GitHub Release v0.4.0**: Published release with updated wheel and source distribution packages.

### 2. REA MCP Web Stability & Typography Engine (v0.3.0)
- [x] **REA MCP Integration (`rea-agents@6.7.0`)**: Enriched infographic rendering with strict web execution stability patterns.
- [x] **`document.fonts.ready` Synchronization**: Playwright Chromium now waits for complete Google Fonts (Inter, Orbitron) hydration before screenshot capture, eliminating pixelated system fallbacks.
- [x] **Double Animation Frame Settling**: Executes `requestAnimationFrame` twice before DOM capture to ensure CSS Grid, Flexbox, and badge styles have zero layout shifts.
- [x] **Bounding Box Geometric Validation**: Automated verification of `.container` element dimensions to guarantee zero blank or truncated infographic outputs.
- [x] **Web Execution Audit Logging**: Captures `pageerror` events and network failures into structured diagnostic logs.
- [x] **Official GitHub Release v0.3.0**: Published release with updated wheel and source distribution packages.

### 3. Telegram MTProto Data Fetcher
- [x] **Native MTProto client via Telethon & StringSession**: Secure user-account message collection without requiring third-party bot tokens.
- [x] **Strict timezone normalization**: UTC timestamps converted to target community timezone (`TIMEZONE` setting, defaulting to `Europe/Madrid`).
- [x] **Decoupled Fixed Time Windows**: Exact clock-window inspection horizons (Morning: 22:00 to 07:00, Midday: 07:00 to 14:30, Evening: 14:30 to 22:00, Full-Day: 00:00 to 23:59). Even if a runner experiences hours of delay, content, timestamps and titles remain 100% accurate without drift or mislabeling.
- [x] **Multi-mode inspection horizons**: Supports relative time horizons (`--hours N`), automatic slot windows, and 24-hour calendar days (`--full-day`).
- [x] **Midnight Boundary Resilience**: Automatic detection for early morning executions (00:00 - 05:59 local time), targeting **yesterday's full calendar day** (00:00:00 to 23:59:59) to prevent empty digests caused by GitHub Actions queue delays.
- [x] **Dynamic slot window expansion**: Gracefully extends the inspection horizon backwards if runner queues delay the evening run past midnight.

### 4. AI Digest Engine (Google Gemini)
- [x] **5-Model Resilience Cascade**:
  1. `gemini-3.8-flash` (Primary: maximum reasoning and wit).
  2. `gemini-3.5-flash` (Fallback 1: high speed and quality).
  3. `gemini-3.5-flash-lite` (Fallback 2: lightweight efficiency).
  4. `gemini-2.0-flash` (Fallback 3: high availability).
  5. `gemini-2.0-flash-lite` (Fallback 4: ultimate continuity fallback).
- [x] **Exponential backoff retries**: Up to 2 retries with 3s and 6s intervals for transient Google API errors (HTTP 503 / 500 / 429).
- [x] **Contextual dynamic subtitles**: Automatically tailored to morning, midday, evening, full-day, or manual runs.
- [x] **Custom titles support**: Easily add custom headlines (`--custom-title "EVENT NAME"`).

### 5. Visual Infographic Rendering & Delivery
- [x] **HTML/CSS dark mode gamer card**: Jinja2 templated with dynamic category badges and responsive typography.
- [x] **Headless Playwright Chromium renderer**: Ultra-crisp Retina x2 device scale factor capture.
- [x] **Automated Telegram delivery**: Delivers rendered PNG directly to Telegram Saved Messages (`'me'`) or configurable chat.

### 6. Serverless GitHub Actions Workflows & Cloud Schedulers
- [x] **Triple workflow architecture**:
  - `daily_summary.yml`: Automated slot digests (07:00, 14:30, 22:00 local) with interactive dropdown selector (`slot: midday | morning | evening | auto`) and `repository_dispatch` webhooks.
  - `full_day_summary.yml`: Automated 24-hour full-day digest (23:58 local) with `repository_dispatch`.
  - `manual_summary.yml`: Interactive on-demand dispatch with custom parameters (`hours_back`, `custom_title`) and `repository_dispatch`.
- [x] **100% Cloud Webhook Automation (cron-job.org compatibility)**: Full support for external cloud schedulers via GitHub `repository_dispatch` API to bypass GitHub Actions cron queue delays entirely.
- [x] **Instant CLI Dispatch Utility (`tools/trigger_summary.py`)**: Trigger any workflow from local terminal with zero delay.
- [x] **Anti-congestion off-peak cron minutes**: Configured at minutes `:02`, `:32`, and `:58` to bypass global GitHub Actions top-of-the-hour queue drops.
- [x] **Template-safe secrets guard**: Workflow step guard `if [ -z "$TELEGRAM_STRING_SESSION" ]` gracefully skips runs on upstream template repository without failing when secrets are not configured, maintaining 100% green status on forks and templates.
- [x] **Python 3.11 strict f-string compatibility (Rule II.24)**: Extracted backslashes outside f-string expressions in card rendering for flawless execution across all Python versions on Ubuntu GitHub runners.
- [x] **CLI empty argument sanitization (`clean_arg`)**: Universal argument sanitizer ensuring empty strings in scheduled/webhook triggers do not cause CLI parsing errors.
- [x] **Node 24 upgrade**: Replaced deprecated actions with `actions/checkout@v6` and `setup-python@v6` for zero-warning runs.
- [x] **Decoupled CI/CD Version Resolution (`.github/scripts/resolve_version.py`)**: Eradicated inline `python -c` in `publish_package.yml`, preventing Bash quote stripping, shell collisions and `NameError` with unquoted booleans.
- [x] **Editable Python package layout**: Standard `src/` distribution with `pip install -e .` and console entrypoint `telegram-ai-summary`.
- [x] **Strict Bilingual Parity (`README.md` & `README_EN.md`)**: Complete technical documentation in English and Spanish with interactive top switcher.
- [x] **Anti-duplication scheduling guidance (`v0.4.3`)**: Documented in workflows and READMEs to disable `on: schedule:` when using `cron-job.org` (`repository_dispatch`) so free-tier GitHub cron delays (3–9h) do not generate duplicate out-of-hours digests.
- [x] **Companion Local Ecosystem Documentation (`v0.4.4`)**: Documented the local `MCP Telegram` server capabilities (ElevenLabs voice bridge, free offline Whisper STT, free Edge TTS replies, REA local synergies, and `strix-security-audit` dual pre-release workflow) across `README.md`, `README_EN.md`, `task.md`, and `walkthrough.md` with zero extra CI/CLI dependencies.
- [x] **Editorial Architecture Diagram (`diagram-design`)**: High-fidelity dark/light/universal SVGs and Retina @2x PNGs embedded with responsive `<picture>` tags.
