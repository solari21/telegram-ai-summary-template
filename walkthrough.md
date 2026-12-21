# Walkthrough: Ecosystem Documentation Sync (v0.4.4)

Synchronized `telegram-ai-summary-template` (`v0.4.4`) with `reconectados-summary-bot` (`v1.2.4`) to document the latest companion local `MCP Telegram` features with zero added CI/CLI dependencies:
- **ElevenLabs Voice Integration & Free Local Tier (0 €)**: `telegram_stage_voice_for_elevenlabs`, `telegram_list_elevenlabs_audio`, `telegram_transcribe_voice_local` (offline Whisper with `.json`/`.srt`), and `telegram_generate_voice_reply_local` (Edge TTS MP3 to `outbox/`).
- **Pre-Release Security Audit (`strix-security-audit`)**: Dual workflow without local Docker (local static/dynamic audit + full Strix optional on GitHub Actions `ubuntu-latest`).
- **Local REA MCP Synergies**: Reference to `telegram_audit_session`, `telegram_inspect_file`, and `telegram_decompile_sticker` alongside `card_renderer.py`.

---

# Walkthrough (Historical): Anti-Duplication Cloud Scheduling Guidance (v0.4.3)

This document certifies the synchronization of `telegram-ai-summary-template` (`v0.4.3`) with the production scheduling fix in `reconectados-summary-bot` (`v1.2.3`).

---

## 1. 🔍 Context & Changes

- **Root Cause in Production**: Running both `cron-job.org` (`repository_dispatch`) and GitHub Actions' native `on: schedule:` simultaneously produced 8 daily digests instead of 4, with the `schedule` runs arriving 3–9+ hours late (e.g., Morning Edition arriving at 16:28 Madrid).
- **Template Update**:
  - Added clear warnings in `.github/workflows/daily_summary.yml` and `.github/workflows/full_day_summary.yml` instructing fork users to disable `on: schedule:` when `cron-job.org` is active.
  - Updated `pyproject.toml` to `0.4.3`, rebuilt `dist/*`, and synchronized `README.md`, `README_EN.md`, `TODO.md`, and `task.md`.

---

# Walkthrough (Historical): Versioned Playwright Cache & CI/CD Self-Healing (v0.4.2)

This document certifies the synchronization of the public template `telegram-ai-summary-template` (`v0.4.2`) with the production fix in `reconectados-summary-bot` (`v1.2.2`), resolving `playwright._impl._errors.Error: BrowserType.launch: Executable doesn't exist` across GitHub Actions workflows.

---

## 1. 🔍 Root Cause & Fix

- **Root Cause**: `requirements.txt` specifies `playwright>=1.40.0`, so upstream PyPI upgrades install a newer Playwright package while `hashFiles('requirements.txt')` stays unchanged. `actions/cache@v4` hit a stale `~/.cache/ms-playwright` archive and skipped `playwright install --with-deps chromium`.
- **Fix**:
  - Added a `playwright-version` step extracting `playwright --version` into `GITHUB_OUTPUT`.
  - Embedded `${{ steps.playwright-version.outputs.version }}` into the `actions/cache@v4` key.
  - Executed `playwright install --with-deps chromium` unconditionally after cache restore for instant no-op verification and automatic self-healing.

---

# Walkthrough (Historical): Structured Outputs & Anti-Crash Resilience (v0.4.1)

This document certifies the synchronization of the public template `telegram-ai-summary-template` with the production engine enhancements for version `v0.4.1`.

---

## 1. 🚀 Summary of Enhancements

- **Enforced `responseSchema`**: Directly instructs the Gemini API to format its response as a typed JSON object, eliminating unwanted array wrapping from fallback models.
- **Defensive Normalization Pipeline (`normalize_summary_data`)**: Automatically inspects the parsed JSON payload and converts any list or non-dict return into a valid template dictionary with all required keys.
- **Dual-Layer Renderer Shield**: `card_renderer.py` normalizes its input dictionary prior to accessing attributes or rendering Jinja2 templates.
- **Refreshed Model Cascade (7 active models)**: `gemini-3.8-flash`, `gemini-3.7-flash`, `gemini-3.6-flash`, `gemini-3.5-flash`, `gemini-3.5-flash-lite`, `gemini-3-flash-preview`, and `gemini-flash-lite-latest` with pruned deprecated endpoints.
- **Optimized 40s Failover**: Ensures swift model failovers when a primary model encounters heavy load.

---

## 2. 🧪 Verification & Release
- AST clean audit verified with 0 undefined references.
- Packaging verified with wheel and sdist in `dist/`.
- Release `v0.4.1` published on GitHub.
