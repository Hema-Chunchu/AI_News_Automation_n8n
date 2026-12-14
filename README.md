# 📰 AI News Daily Digest (n8n + Gemini)

An n8n workflow that collects the latest AI news every morning, uses Google Gemini to pick the **top 5 stories**, summarizes them in simple English, and emails a clean, responsive HTML digest.

## 🚀 What it does
1. **Triggers daily** at 8:05 AM
2. **Fetches** the latest AI news from a Google News RSS feed (AI, LLM, Generative AI)
3. **Limits** the feed to 10 stories
4. **Aggregates** them into one input
5. **Generates** with Gemini: selects the 5 most important stories, writes a short summary and key takeaway for each, and outputs a styled HTML page with source links
6. **Emails** the digest through Gmail

## 🧩 Workflow
```
Schedule Trigger → RSS Read → Limit (10) → Aggregate → Basic LLM Chain (Gemini) → Gmail
```

## 🛠️ Tech Stack
- [n8n](https://n8n.io) – workflow automation
- Google Gemini – story selection, summarization, HTML generation
- Google News RSS – news source
- Gmail (OAuth2) – delivery

## ⚙️ Setup
1. Run n8n using any method (n8n Cloud, `npm install n8n -g` then `n8n start`, or Docker).
2. Import `workflow.json` (Workflows → Import from file).
3. Add credentials inside n8n:
   - **Google Gemini (PaLM) API key** – from Google AI Studio
   - **Gmail OAuth2**
4. Set your values (see below), then click **Execute workflow** to test.
5. Switch the workflow to **Active** to run it daily.

### Configuration
The workflow reads these variables with `$env`. Copy `.env.example` to `.env` and fill them in:

| Variable | Purpose |
|---|---|
| `RECIPIENT_EMAIL` | Who receives the digest |
| `EMAIL_SUBJECT` | Email subject line |
| `NEWS_RSS_URL` | RSS feed to read |
| `NEWS_ITEM_LIMIT` | How many articles to fetch |
| `TOP_STORIES` | How many stories Gemini selects |
| `GENERIC_TIMEZONE` | Timezone for the schedule |

Also set `N8N_BLOCK_ENV_ACCESS_IN_NODE=false`, or n8n will block the variables.

> **n8n Cloud** does not allow `$env`. On Cloud, replace the `{{ $env.* }}` expressions in the workflow nodes with fixed values.

### Optional: run with Docker
A `docker-compose.yml` is included. It loads your `.env` automatically:
```
docker compose up -d
```
Then open http://localhost:5678.

## 📸 Screenshots
![Workflow](Screenshots/workflow.png)
![Sample Email](Screenshots/output.png)

## 🔮 Future Improvements
- Generate a banner image using Templated.io
- Auto-post to Instagram using the Instagram Graph API
- Support multiple news sources and categories

## 👩‍💻 Author
**Chunchu Hema**