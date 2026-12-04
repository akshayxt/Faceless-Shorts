# BabyBeats Rhymo — Complete Project Handover & Environment Blueprint

> [!IMPORTANT]
> **Security Notice:** This repository (`akshayxt/Faceless-Shorts`) is **public**. No raw tokens, API keys, or passwords are stored in this file. All secrets live exclusively in:
> - **GitHub Actions Secrets** (`Settings -> Secrets and variables -> Actions`)
> - **Render Environment Variables** (`babybeats-cloud-autopilot` service)
> - **Local Git-Ignored Configs** (`automation/data/telegram_config.json`, `automation/creds/`)

---

## 1. Project Identity & Current Progress
- **Channel:** **BabyBeats Rhymo** (`UCR-Di4-tEAdUM7oPzlGn-vg`)
- **Niche & Audience:** US English Kids Cartoons, Science Curiosity & Moral Stories (`en-US`, `am_puck` TTS, Category `27` Education, `made_for_kids: true`)
- **Brand Characters:** Leo (curious cartoon kid) & Rhymo (science mascot), `#F4F1EA` background, `#FFD43B` accent, `#D62839` alert, `#18181B` ink
- **Publishing Schedule:** Daily Short at **3:30 PM US Eastern** (`15:30 EST` / `-05:00` -> `20:30:00Z` through March 13, 2027; `15:30 EDT` / `-04:00` -> `19:30:00Z` from March 14, 2027 onward)

### Production & Upload Status (as of 2026-12-04)
- **Batch 1–2 (Jan 01 – Feb 28, 2027 · Days 1–110):** **110 / 110 COMPLETE**
  - `20` Uploaded & Public · `90` Scheduled on YouTube · `0` Remaining
- **Batch 3 (March 01 – March 31, 2027 · Days 111–141):** **10 / 31 RENDERED & QUEUED (Paused at Day 120)**
  - Script `automation/generate_march_story_videos.py` authored with 31 unique stories (`01_03_27` to `31_03_27`).
  - `01_03_27_short` through `10_03_27_short` (`10` videos) are rendered, `ffprobe`-verified (`1080x1920`), queued as `READY_FOR_UPLOAD` in `automation/data/upload_queue.json`, and pushed to `origin/main`.
  - Remaining `21` March videos (`11_03_27` to `31_03_27`, marked `pending` in `automation/data/30day_topic_queue.json`) can be rendered anytime by running:
    `C:\Users\Admin\.faceless-shorts\venv\Scripts\python.exe automation\generate_march_story_videos.py --start 11 --end 31`

---

## 2. Local Development Environment (Windows)
- **Workspace Root:** `G:\Faceless-Shorts`
- **Python Virtualenv:** `C:\Users\Admin\.faceless-shorts\venv\Scripts\python.exe`
- **Video Render Stack:** Kokoro TTS (`voice.py`) -> Whisper word alignment (`words.py`) -> Headless Chrome (`capture.mjs`, `inside-out` template) -> SFX/music mixer (`mix.py`) -> `ffmpeg` + `ffprobe` (`1080x1920`, H.264 + AAC 48kHz)
- **Generator Scripts:**
  - January: `automation/generate_january_story_videos.py`
  - February: `automation/generate_february_story_videos.py`
  - March: `automation/generate_march_story_videos.py` (`--start N --end M`)
  - Shared Caption Fix: `skills/faceless-shorts/styles/inside-out/example/src/core/captions.js` clamps fallback index (`Math.min(ws.length - 1, ...)`) to prevent out-of-bounds crashes.

---

## 3. Cloud Infrastructure ($0 Free Tier Architecture)

### A. Render Cloud Web Service (`babybeats-cloud-autopilot`)
- **Public URL:** `https://babybeats-cloud-autopilot.onrender.com`
- **Render Dashboard:** `https://dashboard.render.com/web/srv-dbqklv6c6qcc73fku1tg`
- **Config File:** `render.yaml` (`python automation/cloud_server.py`)
- **Key Endpoints:**
  - `/health` — Uptime wakeup check
  - `/dashboard` — Live HTML growth cockpit
  - `/status` — JSON telemetry summary
  - `/run?max_uploads=10&blocking=1&token=<CRON_SECRET>` — Cloud autopilot trigger
- **Required Env Vars on Render:**
  - `GITHUB_REPOSITORY` = `akshayxt/Faceless-Shorts`
  - `GITHUB_BRANCH` = `main`
  - `GITHUB_TOKEN` = `<GitHub PAT with repo + workflow write access>`
  - `ZAPIER_MCP_TOKEN` = `<Zapier MCP Bearer Token>`
  - `ZAPIER_CONNECTION_ID` = `0223131b-a753-821b-a6ed-3cf66ef41b3e`
  - `MAKE_WEBHOOK_URL` = `<Make.com Webhook URL>`
  - `TELEGRAM_BOT_TOKEN` = `<BotFather Token>`
  - `TELEGRAM_CHAT_ID` = `-1001997761568`
  - `TELEGRAM_OWNER_ID` = `8017642813`
  - `CRON_SECRET` = `<Render Cron Auth Secret>`

### B. External Keep-Alive Cron (`cron-job.org`)
- **Job 1 (`BabyBeats Render Wakeup`):** `GET /health` every 6h (`0 */6 * * *`)
- **Job 2 (`BabyBeats Cloud Autopilot Run`):** `GET /run?max_uploads=10&blocking=1&token=<CRON_SECRET>` every 6h

### C. GitHub Actions Workflow
- File: `.github/workflows/autopilot_upload.yml`
- Schedule: `5 0,6,12,18 * * *` (UTC) + manual `workflow_dispatch`
- Uses GitHub Secrets: `ZAPIER_MCP_TOKEN`, `ZAPIER_CONNECTION_ID`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, optional `YOUTUBE_TOKEN_JSON`.

---

## 4. Dual YouTube Upload Pipelines

### Method 1: Primary Scheduled Uploader (Zapier MCP)
- Controlled by `automation/cloud_autopilot.py`
- Fetches pending items (`READY_FOR_UPLOAD`) and passes raw GitHub CDN URLs (`https://raw.githubusercontent.com/akshayxt/Faceless-Shorts/main/videos/<id>/renders/<id>.mp4`) to Zapier YouTube action.
- Auto-rotates into cooldown when Zapier's 100 tasks/month free tier throttles.

### Method 2: Secondary On-Demand Direct Uploader (Make.com)
- **Module:** `automation/make_uploader.py` (`automation/data/make_config.json`)
- **Make.com Scenario:** `7188007` (*Integration YouTube*, US2 cluster, `https://us2.make.com/3520941/scenarios/7188007/edit`)
- **Module Flow:**
  1. `Module 2 (Webhooks - Custom webhook)`: Instant trigger (`BabyBeats YouTube Uploader`)
  2. `Filter (Has Video URL)`: Checks `2.video_url` Exists AND `!= ""`
  3. `Module 4 (HTTP - Download a file)` + `Skip 6` error handler (prevents 404 from auto-deactivating scenario)
  4. `Module 5 (YouTube - Upload a Video)`: Uploads binary `.mp4` as `Private`, Category `27`, `Made for kids: Yes`, maps `Publish at` = `{{2.publish_at}}` for immediate YouTube scheduling.
- **Media Preservation Rule:** `auto_clean_archive.py` supports `purge_media=False` so Make.com can reliably download committed `.mp4` files from GitHub CDN before cleanup.
- **Trigger:** Inline button `[Upload (Make.com)]` or `/make` / `/makeupload` in Telegram bot.

---

## 5. Telegram Control Plane & Data Files
- **Bot Script:** `automation/telegram_bot.py` (`@XTAutomationRobot`, Owner `8017642813`, Chat `-1001997761568`)
- **Moderation & Archiver:** `automation/telegram_moderation.py`, `automation/chat_archiver.py`
- **State Files (`automation/data/`):**
  - `upload_queue.json` — Master schedule, YouTube IDs, specs, upload status
  - `uploaded_videos_archive.json` — Permanent metadata archive for uploaded/purged videos
  - `30day_topic_queue.json` — Scored topic backlog & daily entries (Days 1–141)
  - `make_config.json` — Make.com secondary uploader config & status
  - `growth_dashboard.md` / `automation/dashboard.html` — Regenerated via `python automation/refresh_dashboard.py`
  - `telegram_config.json` — **GIT-IGNORED** local bot credentials

---

## 6. Agent Onboarding Checklist (For New AI Agent)
1. Clone `https://github.com/akshayxt/Faceless-Shorts.git` (`main` branch).
2. Restore git-ignored local secrets (`automation/data/telegram_config.json`, `GITHUB_TOKEN`, `ZAPIER_MCP_TOKEN`, `CRON_SECRET`, `MAKE_WEBHOOK_URL`) from the user's private handover prompt into local env / Render / GitHub Secrets.
3. Verify Render health (`/health` & `/status`) and GitHub sync (`automation/github_sync.py`).
4. Check `upload_queue.json` for `READY_FOR_UPLOAD` items and ensure their `videos/<id>/renders/<id>.mp4` binaries exist on `origin/main` so Make.com & Zapier CDN fetches succeed.
5. Whenever queue or video files change, run `python automation/refresh_dashboard.py` before committing.
