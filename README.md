# Brightwave support bot: public demo

A live demo of an AI support assistant that answers **only** from a small help centre (12 articles about a fictional electronics store), shows the source article for every answer, declines off-topic questions, and asks for an email when it can't answer.

## Run it on your computer
```
pip install -r requirements.txt
set OPENAI_API_KEY=sk-...        (Windows PowerShell: $env:OPENAI_API_KEY="sk-...")
uvicorn app:app --reload
```
Open http://127.0.0.1:8000. Without a key it still works in "quote mode" (answers by quoting the matching article), which is handy for testing for free.

## Deploy on Render (free)
1. Put this folder in a GitHub repo (e.g. MooZaher/support-bot-demo). There are no secrets in the code.
2. On render.com: New → Blueprint → pick the repo (it reads render.yaml). Or New → Web Service with the build and start commands from render.yaml.
3. Add the environment variable OPENAI_API_KEY (your own key, never a client's).
4. Your demo link is https://<service-name>.onrender.com

The free plan sleeps after ~15 minutes without visitors; the first visit then takes up to ~50 seconds (the page shows "Waking up the demo server"). Upgrade to Starter (about $7/month) only if you start sending lots of proposals with this link.

## How spending stays near zero
| Control | Default | What it does |
|---|---|---|
| Search gate | MIN_SCORE 2.2 | Off-topic questions never reach the AI, so they cost $0 |
| Per visitor | MAX_PER_VISITOR 15/day | Each client can try 15 messages a day |
| Whole bot | DAILY_AI_CAP 300/day | After 300 AI answers in a day it switches to free quote mode |
| Question length | MAX_INPUT_CHARS 300 | Stops long pasted prompts |
| Answer length | MAX_ANSWER_TOKENS 250 | Short answers |
| Model | OPENAI_MODEL gpt-4o-mini | Use the cheapest current small model (check OpenAI's pricing page) |

Each AI answer sends about 1,000 tokens and gets back up to 250, so with a small model 1,000 answers cost well under $1. Even a busy month of client visits should stay at a few dollars.

**Hard cap (do this):** in your OpenAI account, use a separate project for this demo, buy a small prepaid credit (e.g. $5) and **turn auto-recharge off**. When the credit runs out the bot simply switches to quote mode instead of failing, and you can never be billed more than you loaded. Also set a project budget alert.

## Change the store or the articles
Edit kb.json: each article has an id, title, keywords (extra words people might use) and text. Restart the server. To make a version for a client's niche (a clinic, a SaaS, a hotel), swap kb.json and the topic list and starter questions at the top of the script in static/index.html.

## Privacy
Emails typed into the fallback form are **not stored**: the demo only confirms the format. No chat history is saved on the server.
