# Java Backend Job Scraper — n8n Workflow

Automatically scrapes Java Backend Developer jobs (5 years experience) from **Naukri**, **LinkedIn** and **Instahyre** every morning and sends a summary to **Telegram** + stores everything in **Google Sheets**.

---

## What It Does

- Scrapes top 5 most recent Java Backend jobs from 3 sites in parallel
- Filters jobs posted in the last 24 hours only
- Removes duplicate listings automatically
- Stores jobs in Google Sheets with an Applied / Not Applied tracker
- Sends one Telegram message with all jobs — not 15 separate pings
- Runs daily at 9AM automatically

## Workflow Flow

```
Manual / Schedule Trigger
    ↓
TinyFish (Naukri) + TinyFish (LinkedIn) + TinyFish (Instahyre) — parallel
    ↓
Split (x3) → Merge All Jobs → Remove Duplicates → Map Fields
    ↓
Google Sheets (Append Row)
    ↓
Aggregate → Telegram (one summary message)
```

---

## Prerequisites

| Tool | Cost | Link |
|---|---|---|
| n8n (self-hosted) | Free | https://n8n.io |
| TinyFish API Key | Free tier available | https://agent.tinyfish.ai/api-keys |
| Google Sheets | Free | https://sheets.google.com |
| Telegram Bot | Free | via @BotFather |
| Docker (for Mac/Windows) | Free | https://docker.com/products/docker-desktop |

---

## Setup Guide

### Step 1 — Self-host n8n

#### Mac

```bash
# Install Docker Desktop from docker.com first, then run:
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  n8nio/n8n
```

Open http://localhost:5678 in your browser.

To run persistently in background:

```bash
docker run -d \
  --restart unless-stopped \
  --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  n8nio/n8n
```

#### Windows

```powershell
# Install Docker Desktop from docker.com first, then run in PowerShell:
docker run -it --rm `
  --name n8n `
  -p 5678:5678 `
  -v "$env:USERPROFILE\.n8n:/home/node/.n8n" `
  n8nio/n8n
```

Open http://localhost:5678 in your browser.

To run persistently in background:

```powershell
docker run -d `
  --restart unless-stopped `
  --name n8n `
  -p 5678:5678 `
  -v "$env:USERPROFILE\.n8n:/home/node/.n8n" `
  n8nio/n8n
```

> **Windows note:** Docker requires WSL2. The Docker Desktop installer will prompt you to enable it automatically.

---

### Step 2 — Enable Community Nodes

1. In n8n → bottom-left corner → **Settings**
2. Click **Community nodes** in the left sidebar
3. Toggle on **Allow installing community packages**
4. Click **Install a community package**
5. Type `n8n-nodes-tinyfish` → click **Install**
6. Refresh the page once after installation

---

### Step 3 — Import the Workflow

1. In n8n → click **+ New workflow**
2. Top-right **···** menu → **Import from file**
3. Select `java-backend-job-scraper.json` from this folder
4. The workflow loads with all nodes visible

---

### Step 4 — Set Up Google Sheets

#### Create the Sheet

1. Go to https://sheets.google.com → create a new spreadsheet
2. Name it **Job Tracker**
3. In Row 1 add these exact headers (one per column):

```
Job Title | Company | Location | Experience | Salary | Skills | Job URL | Source | Scraped Date | Applied
```

#### Add Applied Dropdown (Red / Green)

1. Select column J (the Applied column)
2. **Data → Data validation → Add rule → Dropdown**
3. Add two options: `Not Applied` and `Applied` → Done
4. **Format → Conditional formatting**
5. Rule 1: Text is exactly `Not Applied` → fill color Red → Done
6. Rule 2: Add another rule → Text is exactly `Applied` → fill color Green → Done

#### Get Your Sheet ID

Your sheet URL looks like:
```
https://docs.google.com/spreadsheets/d/YOUR_SHEET_ID_HERE/edit
```
Copy the ID between `/d/` and `/edit`.

---

### Step 5 — Set Up Credentials

#### TinyFish API

1. Go to https://agent.tinyfish.ai/api-keys → sign up free → create API key
2. In n8n → click any **TinyFish node** → Credential dropdown → **Create new**
3. Paste the API key → Save
4. Set the same credential on all 3 TinyFish nodes

#### Google Sheets OAuth2 (Mac)

> Self-hosted n8n requires a Google OAuth app. Follow these steps:

1. Go to https://console.cloud.google.com → create a new project (e.g. `n8n-jobs`)
2. **APIs & Services → Library** → search `Google Sheets API` → Enable
3. **APIs & Services → OAuth consent screen** → External → fill App name + email → Save
4. On Scopes tab → Add or Remove Scopes → search `sheets` → tick `spreadsheets` → Update → Save
5. On Test Users tab → Add Users → add your Gmail → Save
6. **APIs & Services → Credentials → + Create Credentials → OAuth client ID**
   - Application type: **Web application**
   - Authorized JavaScript origins: `http://localhost:5678`
   - Authorized redirect URIs: `http://localhost:5678/rest/oauth2-credential/callback`
   - Click Create → copy Client ID and Client Secret
7. In n8n → click **Google Sheets node** → Create new credential
8. Paste Client ID and Client Secret → click **Sign in with Google** → approve

#### Google Sheets OAuth2 (Windows)

Same steps as Mac above — the redirect URI is the same:
```
http://localhost:5678/rest/oauth2-credential/callback
```

#### Telegram Bot

1. Open Telegram → search **@BotFather** → send `/newbot`
2. Give it a name and username → copy the **Bot Token**
3. Search **@userinfobot** → send `/start` → copy your **Chat ID**
4. In n8n → click **Telegram node** → Create new credential → paste Bot Token → Save
5. In the Telegram node → replace `YOUR_TELEGRAM_CHAT_ID` with your Chat ID

---

### Step 6 — Configure the Workflow

#### Google Sheets node
- Replace `YOUR_GOOGLE_SHEET_ID` with your actual Sheet ID
- Set Sheet name to `Sheet1` (or whatever you named it)

#### Telegram node
- Replace `YOUR_TELEGRAM_CHAT_ID` with your Chat ID number
- Replace `YOUR_GOOGLE_SHEET_ID` in the message text with your Sheet ID

---

### Step 7 — Test and Activate

1. Click **Test workflow** (bottom of canvas)
2. Watch each node turn green one by one
3. Check Google Sheets — rows should appear within ~60 seconds
4. Check Telegram — one summary message should arrive
5. If all working → toggle **Active** switch (top-right) for daily 9AM runs

---

## Troubleshooting

| Issue | Fix |
|---|---|
| TinyFish returns empty result | Change Split node field from `resultJson` to `result.result` |
| Naukri times out | Increase timeout to `120000` in TinyFish — Naukri node options |
| Google Sheets error 401 | Delete credential and recreate — check Client ID has no extra spaces |
| Telegram sends 15 messages | Make sure Aggregate node is between Google Sheets and Telegram |
| Workflow stops mid-run | Check Docker is still running — `docker ps` in terminal |

---

## Customisation

- **Change role** — update the URL and goal in each TinyFish node
- **Change experience** — update `experience=5` in URLs
- **Add more sites** — duplicate a TinyFish + Split pair, connect to Merge node
- **Change schedule** — click Schedule Trigger → change the hour
- **Add more columns** — add fields in Map Fields code node + Google Sheet headers

---

## Tech Stack

| Tool | Purpose |
|---|---|
| n8n | Workflow automation orchestrator |
| TinyFish Web Agent | Browser-based scraping with plain English goals |
| Google Sheets | Job storage and tracker |
| Telegram Bot | Daily job alert notifications |
| Docker | Self-hosting n8n locally |


---

## License

MIT — free to use, modify and share.
