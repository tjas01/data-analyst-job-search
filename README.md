# Data Analyst Job Search — BC

An automated job feed that fetches analyst postings from 9 sources every morning, scores each one against a specific candidate profile using **Gemini AI**, and surfaces the top 5 matches directly in this README — no email, no manual searching.

Built for: Business Analyst, Business Systems Analyst, Data Analyst, SAP/ERP Analyst, Supply Chain Analyst roles in **Metro Vancouver / BC**.

---

## Top 10 Job Matches

<!-- JOBS_START -->

*Last updated: 2026-11-30 10:16 PM PST*

### Postings from the last 24 hours

*No new dated postings in the last 24 hours.*

### Open roles (no timestamp available)

**1. GTM Senior Business Systems Analyst, Marketing & Pre-Sales | Ramp | Remote | FullTime**
- Posted: Unknown
- Link: https://jobs.ashbyhq.com/ramp/aa433e44-f095-484b-a46a-a330583d84b0
- Match score: 8/10
- Why this fits: Strong keyword match (Python scorer, Gemini unavailable). Signals: title is a top-priority BSA role.

**2. Senior Data Analyst, GTM | Unknown | Remote | Unknown**
- Posted: Tue, 03 No
- Link: https://jobicy.com/jobs/152315-senior-data-analyst-gtm
- Match score: 6/10
- Why this fits: Moderate keyword match (Python scorer, Gemini unavailable). Signals: title matches target analyst roles.

**3. Staff Data Analyst, Marketing | 1Password | Remote | FullTime**
- Posted: Unknown
- Link: https://jobs.ashbyhq.com/1password/45393747-1ed7-4eb9-bcda-4c74fe5e9824
- Match score: 6/10
- Why this fits: Moderate keyword match (Python scorer, Gemini unavailable). Signals: title matches target analyst roles.

**4. Marketing Operations Analyst  | D2l | Canada | Unknown**
- Posted: Unknown
- Link: https://www.d2l.com/careers/jobs/?job_id=8333965&gh_jid=8333965
- Match score: 5/10
- Why this fits: Moderate keyword match (Python scorer, Gemini unavailable). Signals: partial keyword match on title.

**5. Finance Systems Analyst - Integrations and Automation | 1Password | Remote | FullTime**
- Posted: Unknown
- Link: https://jobs.ashbyhq.com/1password/9d3f7564-490b-4107-b315-ece3146760a8
- Match score: 4/10
- Why this fits: Weak keyword match (Python scorer, Gemini unavailable). Signals: partial keyword match on title.

<!-- JOBS_END -->

---

## How It Works

```
GitHub Actions (7 AM PST daily)
        |
        v
fetch_jobs.py
        |
        +-- Canada Job Bank (RSS)
        +-- Remotive (JSON API)
        +-- We Work Remotely (RSS)
        +-- Jobicy (RSS)
        +-- Greenhouse (JSON API — 30 BC companies)
        +-- Lever (JSON API — 28 BC companies)
        +-- Ashby (JSON API — 24 BC companies)
        +-- WorkBC (JSON API)
        +-- BC Public Service (Workday API)
        |
        v
  Filter: last 24 hours (ATS sources pass through — they only serve open roles)
        |
        v
  Skip jobs already in data/jobs_history.json
        |
        v
  Score each new job with Gemini 1.5 Flash (0–10 + reason)
        |
        v
  BC location filter — drop non-BC roles
        |
        v
  Score with Python keywords + Gemini AI (Python used as fallback)
        |
        v
  Drop hard excludes (score 0), take top 5 dated + top 5 undated
        |
        v
  Write JOBS.md + update this README + commit back to repo
```

---

## Job Sources

| # | Source | Type | Coverage |
|---|--------|------|----------|
| 1 | Canada Job Bank | RSS | BC government-verified listings |
| 2 | Remotive | JSON API | Remote-first global, data + management |
| 3 | We Work Remotely | RSS | Remote-first, data/analytics + business |
| 4 | Jobicy | RSS | Remote, data-science, Canada region |
| 5 | Greenhouse | JSON API | 30 BC tech companies (Hootsuite, Lululemon, Clio, etc.) |
| 6 | Lever | JSON API | 28 BC tech companies (Kabam, Tipalti, CGI, etc.) |
| 7 | Ashby | JSON API | 24 BC startups (1Password, dbt Labs, Hightouch, etc.) |
| 8 | WorkBC | JSON API | BC provincial job board |
| 9 | BC Public Service | Workday API | BC government jobs |

All sources are free with no API keys required (except Gemini for scoring).

---

## Scoring Profile

Each job is scored 0–10 against this profile:

**Target roles:** Business Systems Analyst, Business Analyst, ERP/SAP Analyst, Data Analyst, Supply Chain Analyst

**Background:** MBA in Business Analytics, Power BI PL-300, 5+ years across supply chain, SaaS, IT

**Tools:** SAP S/4HANA, Power BI, SQL, Microsoft Fabric, Power Automate, Tableau, Python, Azure DP-900

**Location:** Metro Vancouver / Surrey / BC only

**Hard excludes (score 0):** Roles outside BC, roles requiring citizenship/security clearance

---

## Setup

1. Fork this repo
2. Go to **Settings → Secrets and variables → Actions → New repository secret**
3. Add `GEMINI_API_KEY` with your [Google AI Studio](https://aistudio.google.com/app/apikey) free-tier key
4. Go to **Actions → Daily Job Search → Run workflow** to test immediately

The workflow runs automatically every day at **7:00 AM PST**.

---

## Files

```
data-analyst-job-search/
├── .github/workflows/
│   └── job_search.yml         # Runs daily at 8am PST
├── scripts/
│   └── fetch_jobs.py          # All fetching, scoring, and output
├── data/
│   └── jobs_history.json      # Rolling 25-day log (auto-committed)
├── JOBS.md                    # Top 5 matches (auto-committed)
├── requirements.txt
└── README.md                  # This file — jobs section auto-updated
```

---

## History

`data/jobs_history.json` tracks every surfaced job. Jobs older than 25 days are automatically pruned on each run, preventing the same listing from being re-scored daily.

---

*Built by [Tejas Vyasam](https://linkedin.com/in/tejasvyasam)*
