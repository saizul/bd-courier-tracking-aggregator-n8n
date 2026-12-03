# Bangladesh Courier Tracking Aggregator — Pathao, Steadfast, RedX & Paperfly in One Board

Merchants in Bangladesh ship with several couriers and check each merchant panel separately. This aggregator detects the courier from the tracking ID, normalises every courier's own status words into one model, flags returns, holds and delays, and writes a Bangla update for each customer.

**▶ Live demo:** https://n8n.saizul.com/form/demo-courier-tracking  
**📄 Case study:** https://saizul.com/project/?id=bd-courier-tracking

> **Note:** This public demo runs on free AI models (Groq gpt-oss and OpenRouter free models), so accuracy is limited. With paid, better models the output is much better.
>
> **নোট:** এই ডেমোতে ফ্রি AI মডেল ব্যবহার করা হয়েছে, তাই নির্ভুলতা সীমিত। পেইড ও উন্নত মডেল ব্যবহার করলে আউটপুট অনেক ভালো হবে।

## The problem

Each courier panel uses different status names and screens. Returned and held parcels are noticed days late, customers call to ask where their parcel is, and nobody has one view of what needs action today.

## Architecture

```mermaid
flowchart LR
  S0["Tracking IDs<br/><small>from orders or a sheet</small>"]
  S1["SW1 · Detector<br/><small>which courier?</small>"]
  S2["SW2 · Adapters<br/><small>one per courier → one status model</small>"]
  S3["Exceptions<br/><small>returned · on hold · delayed</small>"]
  S4["SW3 · Notifier<br/><small>AI · Bangla SMS per parcel</small>"]
  S5["Merchant brief<br/><small>what to do today</small>"]
  S0 --> S1
  S1 --> S2
  S2 --> S3
  S3 --> S4
  S4 --> S5
```

## Workflows (4)

| Workflow | What it does |
|---|---|
| Main · Track all parcels (public form) | Accepts up to 20 tracking IDs, de-duplicates them and renders the unified board. |
| SW1 · Detect courier | Pattern rules recognise Pathao, Steadfast, RedX and Paperfly demo formats and reject anything else. |
| SW2 · Fetch + normalise | Simulated courier responses in each courier's own wording, mapped to Picked, In transit, At hub, Out for delivery, Delivered, Returned or On hold, with a timeline. |
| SW3 · Customer updates | Free LLM writes a short Bangla or English update per parcel and a merchant brief of today's actions. |

## Try the demo

1. Open the demo: sample tracking IDs are pre-filled (one has an invalid format).
2. Press Track and read the unified board and the exceptions.
3. Change the IDs (formats PTH-123456, SF-1234567, RDX-123456, PPF-12345) to see other statuses.

## What it changes

- One board instead of four courier panels
- Returns and holds are flagged the same day
- Customers get proactive Bangla updates, so fewer "where is my parcel" calls
- In production: each courier's merchant API on a schedule, results written to your order system

## Run it on your own n8n

1. Create two credentials in n8n: **Groq** (free key from console.groq.com) and **OpenRouter** (free key from openrouter.ai). Only free models are used: `openai/gpt-oss-120b`, `openai/gpt-oss-20b`, `whisper-large-v3-turbo` on Groq and `:free` NVIDIA Nemotron models on OpenRouter as the fallback.
2. Import the JSON files from `workflows/` **in this order** (sub-workflows first, main last):
   - `workflows/sub-1-detect-courier-rules.json` — BD2 · Courier tracking · 1 Detect courier (rules)
   - `workflows/sub-2-fetch-normalise-status-simulated-apis.json` — BD2 · Courier tracking · 2 Fetch + normalise status (simulated APIs)
   - `workflows/sub-3-customer-updates-in-bangla-ai.json` — BD2 · Courier tracking · 3 Customer updates in Bangla (AI)
   - `workflows/main-bd-courier-tracking-aggregator.json` — BD 2 · Courier Tracking Aggregator (public demo · main)
3. Open every HTTP Request / AI node and select your Groq or OpenRouter credential (the files contain placeholders, never keys).
4. In the main workflow, point each *Execute Workflow* node to the imported sub-workflow (n8n gives imported workflows new ids).
5. Publish/activate the sub-workflows, then the main workflow, and open the form URL n8n shows on the trigger node.

Every public entry point keeps an hourly and daily rate limit (`$getWorkflowStaticData`) and validates input. All sample data is fake.

## FAQ

**Is the tracking data real?**  
No. The demo simulates courier responses so it can run publicly. The production version uses each courier's official merchant API with your keys.

**Can it run automatically every hour?**  
Yes. A schedule trigger checks every open parcel and only messages customers when the status changes.

**Can it handle COD settlement?**  
Yes. Delivered COD parcels can be matched against courier payout reports in the same workflow family.

**Which couriers are supported?**  
Any courier with an API or panel export. Pathao, Steadfast, RedX and Paperfly are the common ones; each is one adapter.

## Built by

Saizul Amin — AI agent and automation developer, Dhaka, Bangladesh. Want this connected to your real CRM, courier, payment or accounting systems? See https://saizul.com/ai-automation-services/ or get in touch at https://saizul.com/contact/.

More live demos: https://saizul.com/ai-automation-projects/

License: MIT
