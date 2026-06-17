# project-tracker-template

A personal GitHub project dashboard that keeps all your repos visible in one place — with status tracking, AI prompts to get unstuck, and a daily email when projects go idle.

**[See it live →](https://tracker.stayflowhq.com)** *(hotbullet's version)*

---

![Dashboard preview](https://img.shields.io/badge/status-template-blue) ![License](https://img.shields.io/badge/license-MIT-green)

---

## What you get

- **Live dashboard** — all your GitHub repos (public + private) on one page
- **Status cards** — Live / Building / Pre-code / Stalled / New
- **Progress bars** — set manually per project
- **Project age** — calculated from repo creation date
- **AI prompt buttons** — one click copies a tailored prompt (Continue, Unstick, MVP, README, Pitch, Debug)
- **KPI strip** — active this month, languages, avg idle, most neglected
- **Language bar** — visual breakdown of your tech stack
- **Daily email digest** — lists every project idle for N days, sorted by longest
- **Password login** — simple client-side auth
- **Settings panel** — gear icon shows current config, links to GitHub editor
- **Auto-updates** — new repos appear automatically within a configurable interval

---

## Setup (15 minutes)

### 1. Fork this repo

Fork → name it **`project-tracker`** (must be public so `repos.json` is accessible).

> **Note:** `repos.json` will contain your repo names and metadata. Private repo *code* stays private — only names, descriptions, and push dates are stored.

---

### 2. Edit `index.html` — 4 things to change

Open `index.html` and find the config block at the top of the `<script>` section:

```js
// STEP 1 — your GitHub username
const GITHUB_USERNAME = "YOUR_GITHUB_USERNAME";

// STEP 2 — login credentials
const LOGIN_USER = "admin";
const LOGIN_PASS = "changeme";

// STEP 3 — describe your projects
const META = {
  "my-app": { status:"active", why:"What this does and why it matters.", progress:40 },
};

// STEP 4 — optional: customize motivational messages
const MOTIVES = [ ... ];
```

**Status options:** `"live"` · `"active"` · `"precode"` · `"stalled"`

Repos not listed in `META` auto-appear as **New**.

---

### 3. Edit `config.json`

```json
{
  "email": {
    "to": "you@example.com",
    "stale_threshold_days": 3,
    "digest_hour_utc": 2,
    "digest_days": "daily",
    "exclude_repos": ["project-tracker"]
  },
  "tracker": {
    "url": "https://your-tracker-url.com",
    "update_interval_hours": 6
  }
}
```

`digest_days` options: `daily` · `weekdays` · `weekends` · `monday` … `sunday`

---

### 4. Add GitHub secrets

Go to your repo → **Settings → Secrets → Actions** and add:

| Secret | How to get it |
|--------|--------------|
| `VITALS_READ_TOKEN` | [Create a fine-grained PAT](https://github.com/settings/tokens?type=beta) — enable **Metadata: read-only** for all repos |
| `RESEND_API_KEY` | Sign up at [resend.com](https://resend.com) (free tier works) → API Keys → Create |

---

### 5. Trigger the first data fetch

Go to **Actions → Update Repo Vitals → Run workflow**.

This populates `repos.json` with your repos. After this it runs automatically every `update_interval_hours`.

---

### 6. Deploy the dashboard

**Option A — Cloudflare Pages (recommended)**
```bash
npm install -g wrangler
wrangler login
npx wrangler pages deploy . --project-name project-tracker --branch main
```
Then add your custom domain in the Cloudflare dashboard.

**Option B — GitHub Pages**
Go to repo Settings → Pages → Source: `main` branch → `/ (root)`.
Your dashboard will be at `https://YOUR_GITHUB_USERNAME.github.io/project-tracker`.

**Option C — Vercel / Netlify**
Import the repo, set output directory to `/`, deploy.

---

### 7. Update `config.json` with your live URL

Once deployed, update `tracker.url` in `config.json` so the email digest links back to your dashboard.

---

## How it works

```
Your GitHub repos (public + private)
         ↓
  GitHub Action (every hour)
  → checks config.json for interval
  → fetches all repos via API          ← needs VITALS_READ_TOKEN
  → writes repos.json to this repo
         ↓
  repos.json (public, in this repo)
         ↓
  Dashboard (index.html)               ← fetches repos.json on every page load
         ↓
  GitHub Action (every hour)
  → checks config.json for send time
  → emails stale projects              ← needs RESEND_API_KEY
```

---

## Keeping your META up to date

When you start a new project, add it to `META` in `index.html`:

```js
"my-new-repo": { status:"precode", why:"What I'm planning to build.", progress:5 },
```

Repos not in `META` still show up automatically — they just get the **New** badge with no description.

---

## Deploying updates

After editing `index.html`:

```bash
# Cloudflare Pages
npx wrangler pages deploy . --project-name project-tracker --branch main

# GitHub Pages / Vercel / Netlify — just push to main, auto-deploys
git add index.html && git commit -m "update" && git push
```

---

## Made by

[hotbullet](https://github.com/hotbullet) · Built with Claude Code · Jun 2026

*If this helped you, star the repo ⭐*
