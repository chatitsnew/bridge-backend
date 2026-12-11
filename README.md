# Bridge: skills-first hiring

Bridge matches candidates to jobs on what they can do, not on keywords, years of experience or degrees. Built by team **HERE FOR FOOD** for **SAP HackFest 2026**, where we made the Top 10 finalists (South & East region).

## The problem

Traditional resume filters reject people for missing an exact keyword, having fewer years than a cutoff, no degree on file, or a gap in employment. Plenty of capable people never get seen.

## How Bridge works

1. **Reads the resume** and pulls out the skills it states, ignoring negations like "no experience with SQL".
2. **Infers related skills** with a confidence score. Someone who knows React very likely knows JavaScript, HTML and CSS.
3. **Scores each role** using required and preferred skills, and shows the full breakdown: stated, inferred or missing.
4. **Compares with a traditional filter** so you can see who the old way would have rejected, and why.
5. **Suggests a learning pathway** for each missing skill.

**Identity-blind by design:** the scoring functions have no input for name, age, college or pronouns, so they can't be used even by accident. Optional AI skill extraction (GPT-4o through SAP AI Core) only ever sees resume text, and Bridge falls back to its own rule-based engine if the AI call fails.

## API

| Method | Endpoint | What it does |
|---|---|---|
| GET | `/api/jobs` | Lists open roles |
| POST | `/api/analyze` | Full analysis of a candidate across every role |
| POST | `/api/learning-pathway` | Course suggestions for the gaps in one role |
| GET | `/api/fairness-summary` | Latest fairness audit result |
| GET | `/api/health` | Health check |

Example request to `/api/analyze`:

```json
{
  "text": "Built a React dashboard and automated reports in Python...",
  "years": 1,
  "hasDegree": false,
  "hadGap": true
}
```

## Run it

No dependencies, so there's nothing to install. You only need Node.js.

```bash
git clone https://github.com/chatitsnew/bridge-backend.git
cd bridge-backend
npm start
```

Open `http://localhost:3001` for the site, `/app` for the tool itself, and `/api/...` for the API. Set `PORT` to change the port.

AI skill extraction is optional. To turn it on, set the `AICORE_AUTH_URL`, `AICORE_CLIENT_ID`, `AICORE_CLIENT_SECRET`, `AICORE_API_URL` and `AICORE_DEPLOYMENT_ID` environment variables (never commit them). Without them, Bridge uses its own rule-based engine.

## Fairness audit

```bash
npm run audit
```

The audit writes a fake name, age, college and pronoun into each resume's text, runs the full pipeline on both versions, and compares the scores. Latest result: identical scores in **264 of 264** comparisons (12 candidates across 22 roles). The report is saved to `fairness-report.json` and served at `/api/fairness-summary`.

## Project structure

| File | Purpose |
|---|---|
| `server.js` | HTTP server, API routes and the web pages |
| `engine.js` | Skill extraction, inference and job scoring |
| `ai-core.js` | Optional GPT-4o skill extraction through SAP AI Core |
| `learning-pathway.js` | Course suggestions for missing skills |
| `fairness-audit.js` | Identity-swap fairness audit |
| `index.html`, `app.html` | Home page and the Bridge tool |
| `experience.html` | Experimental React + Framer Motion version |

## What's next

- Live course catalog for the learning pathway (it uses a curated list today)
- Public deployment

## Team

HERE FOR FOOD · SRM Institute of Science and Technology, Kattankulathur
