---
layout: post
title: "Summarise BSE filing PDFs with an LLM: one-line summaries in Python"
description: "Get the text of every BSE announcement PDF as JSON, filter out compliance noise, and have any LLM (OpenAI, Claude, Gemini, a local model) write a one-line summary per filing. Real output from 12 filings on 3 Dec 2026, plus the full Python code."
---
A BSE announcement headline tells you almost nothing. On the night of 3 December 2026, Jash Engineering filed something titled **"Press Release"**. Inside the PDF: a controlling-stake acquisition of Quest Flow Controls, a mandatory open offer of up to ₹58.90 crore, and a ₹50 crore preferential issue alongside Ashish Kacholia. Gamco filed an **"Update Under Regulation 30"**. Inside: it had bought 33% of a glass company.

If you only read headlines, you miss both. If you open every PDF yourself, you'll spend your evening on analyst-meet notices and "clarification on price movement" letters. The fix is to let a language model read the PDF and hand you one line.

This guide shows the whole pipeline in Python: get the PDF text as JSON, throw away the noise, summarise the rest with any LLM, and send yourself the result.

## What the raw data looks like

We pulled the latest 12 BSE announcements for 3 Dec 2026 with the [BSE & NSE Corporate Announcements Feed](https://apify.com/guiltless_baluster/india-corporate-announcements?utm_source=blog&utm_medium=llm-summaries-bse-pdfs) with `includePdfText` switched on. All 12 PDFs had extractable text (12/12, no OCR needed), and the run took under 10 seconds. Each row gets these extra fields:

```json
{
  "companyName": "Jash Engineering Ltd",
  "headline": "Press Release",
  "category": "Company Update",
  "attachmentUrl": "https://www.bseindia.com/xml-data/corpfiling/AttachLive/bc9db0e8-....pdf",
  "pdfText": "PRESS RELEASE\nJASH ENGINEERING TO ACQUIRE CONTROLLING STAKE IN QUEST FLOW\nCONTROLS ...",
  "pdfTextChars": 7615,
  "pdfPages": 3,
  "pdfTextTruncated": true
}
```

Sizes vary a lot. Across those 12 filings, the extracted text ranged from **1,568 characters** (a one-page analyst-meet notice) to **10,551** (a 10-page board outcome), with an 18-page NCLT order in between. Most were under 5,000 characters, about 1,200 tokens. That's cheap to send to any modern model, and you can cap it with `pdfTextMaxChars` (we used 6,000).

## Step 1: get announcements with PDF text

```bash
pip install apify-client openai
export APIFY_TOKEN=your_token      # console.apify.com → Settings → Integrations
export OPENAI_API_KEY=your_key     # or any other LLM provider, see below
```

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])

run = client.actor("guiltless_baluster/india-corporate-announcements").call(run_input={
    "exchanges": ["BSE"],
    "daysBack": 1,
    "maxResults": 200,
    "includePdfText": True,       # adds pdfText, pdfPages, pdfTextChars
    "pdfTextMaxChars": 6000,      # enough for the first 2–3 pages
    "onlyNew": True,              # on a schedule: only filings you haven't seen
    "stateKey": "llm-summaries",
})
items = list(client.dataset(run["defaultDatasetId"]).iterate_items())
print(len(items), "filings")
```

`onlyNew` matters once you schedule this. The actor remembers what it already returned under `stateKey`, so each run only gives you (and charges you for) fresh filings.

## Step 2: drop the noise before you pay for tokens

Of our 12 filings, at least four needed no summary at all: two analyst/investor-meet notices, a "clarification on price movement" reply saying the move was "purely market driven", and a board meeting date notice. Filter those by headline and sub-category first:

```python
NOISE = [
    "analyst / investor meet", "investor meet", "trading window",
    "clarification on price movement", "loss of share certificate",
    "certificate under reg. 74(5)", "newspaper publication",
    "compliance certificate", "duplicate share",
]

def is_noise(item):
    text = f"{item.get('headline','')} {item.get('subCategory','')}".lower()
    return any(n in text for n in NOISE)

worth_reading = [i for i in items if i.get("pdfText") and not is_noise(i)]
print(f"{len(worth_reading)} of {len(items)} worth summarising")
```

On a normal trading day BSE publishes several hundred announcements, and a big chunk of them are this kind of routine compliance. Filtering first cuts both your LLM bill and the length of the digest you have to read.

## Step 3: one line per filing

The prompt does most of the work. Ask for numbers, ask for the "so what", and forbid filler:

```python
from openai import OpenAI
llm = OpenAI()

PROMPT = """You summarise Indian stock exchange filings for an investor.
Write ONE line, max 30 words. Lead with what happened, include every
₹ amount, %, share count and date that matters. No boilerplate, no
"the company has informed". If nothing material happened, reply: ROUTINE.

Company: {company}
Headline: {headline}
Filing text:
{text}"""

def summarise(item):
    resp = llm.chat.completions.create(
        model="gpt-4o-mini",   # any small, cheap model is fine for this
        messages=[{"role": "user", "content": PROMPT.format(
            company=item["companyName"],
            headline=item["headline"],
            text=item["pdfText"][:6000],
        )}],
        temperature=0,
    )
    return resp.choices[0].message.content.strip()

for item in worth_reading:
    item["summary"] = summarise(item)
    print(f"{item['companyName']}: {item['summary']}")
```

**Using a different model?** Only `summarise()` changes. With Anthropic's SDK it's `client.messages.create(model=..., max_tokens=100, messages=[...])` and you read `resp.content[0].text`. With Gemini, Groq, or a local model through Ollama's OpenAI-compatible endpoint, point `OpenAI(base_url=..., api_key=...)` at it and keep the code as is.

## Real output from 3 Dec 2026

We ran this prompt with an LLM (Claude) over the extracted text of the 12 filings above. Headline as BSE shows it on the left, one-line summary on the right:

| Company | BSE headline | One-line summary |
|---|---|---|
| Jash Engineering | Press Release | Buying an extra 25.63% of Quest Flow Controls for ₹23.66 cr, taking control; open offer for up to 26% (up to ₹58.90 cr); ₹50 cr preferential infusion with Ashish Kacholia at ₹173.94/share. |
| Mizzen Ventures | Preferential Issue | Board approves buying 99.63% of Tandhan Cotton Mills via share swap (4.21 cr shares at ₹26.60), plus cash preferential issue and warrants; EGM 28 Dec 2026. |
| Gamco | Update under Regulation 30 | Acquired 33% of newly incorporated Shalimar Gamco Glasses (glass maker, no turnover yet) for cash; becomes an associate company. |
| Gamco (two filings) | Reg. 29(2) SAST | Promoter-group members Raj Goenka (5,000 shares) and Rashi Goenka (10,000 shares) bought on the open market on 25 Nov; holdings now 2.41% and 2.88%. |
| EPL | Scheme of Arrangement | NCLT Mumbai (order dated 1 Dec) directs shareholder and unsecured-creditor meetings by video on the merger of Indovida India into EPL; exchanges gave no-objection in Oct. |
| Lemon Tree Hotels | Press Release / Media Release | Opened a 72-room Lemon Tree Hotel in Ayodhya (managed by its subsidiary); now 9 operating hotels in Uttar Pradesh, 17 more in the pipeline. |
| Britannia | ESG rating disclosure | NSE Sustainability revised FY25 ESG score up from 66 to 67 on updated data; FY26 unchanged at 67. |
| Gujjubhai Industries | Board meeting intimation | Board meets 15 Dec 2026 to consider a preferential equity issue and ESOP allotment; trading window closed from 3 Dec. |
| GMM Pfaudler | Clarification on price movement | ROUTINE |
| Stallion India, Fusion CX | Analyst / Investor Meet | ROUTINE (filtered out in step 2) |

Two things to notice:

1. **The two "boring" headlines were the most important filings.** "Press Release" and "Update under Regulation 30" hid a takeover with an open offer and an acquisition. Keyword alerts on headlines would have missed both.
2. **The model sometimes has to work around messy PDFs.** Gamco's acquisition letter says the price was "Rs. 33,000 (Three Thousand only)": the figure and the words don't match. Keep `attachmentUrl` next to every summary so you can open the source in one click when a number matters.

## Step 4: send the digest

Group by company, put the PDF link next to each line, and push it wherever you read things. Telegram is the simplest:

```python
import requests

lines = [f"• *{i['companyName']}*: {i['summary']} ([PDF]({i['attachmentUrl']}))"
         for i in worth_reading if i["summary"] != "ROUTINE"]

requests.post(
    f"https://api.telegram.org/bot{os.environ['TG_TOKEN']}/sendMessage",
    json={"chat_id": os.environ["TG_CHAT"], "text": "\n".join(lines),
          "parse_mode": "Markdown", "disable_web_page_preview": True},
)
```

Our [Telegram alert bot guide](https://lawrekak.github.io/india-stock-filings-api/2026/11/19/telegram-stock-alert-bot-bse-nse.html) covers setting up the bot and scheduling it every 10 minutes during market hours.

## What it costs

- **Announcements:** $2 per 1,000 rows.
- **PDF text:** a separate `pdf-text` event, charged only when text is actually extracted (scanned image PDFs aren't charged). See the [pricing tab](https://apify.com/guiltless_baluster/india-corporate-announcements/pricing?utm_source=blog&utm_medium=llm-summaries-bse-pdfs) for current rates and volume discounts.
- **LLM:** at ~1,200 input tokens and ~40 output tokens per filing, a small model costs a fraction of a cent per filing.

Filter noise before calling the model and run with `onlyNew`, and a full day of BSE filings stays well under a dollar for most watchlists. If you only care about your portfolio, pass `bseScripCodes` and you'll be summarising a handful of filings a day.

## Ideas to take it further

- **Watchlist only:** set `bseScripCodes` to your holdings and skip the noise filter entirely.
- **Structured extraction:** ask the model for JSON (`{"event": ..., "amount_cr": ..., "date": ...}`) instead of a sentence and load it into a database. Pair it with the [order-wins keyword list](https://lawrekak.github.io/india-stock-filings-api/2026/11/22/track-bse-order-wins-automatically.html) to rank orders by size.
- **Results season:** during results weeks, summarise only `category: "Result"` filings and you get a readable earnings tape. See the [results season playbook](https://lawrekak.github.io/india-stock-filings-api/2026/11/26/results-season-playbook-bse-quarterly-results.html).
- **Dividends and bonuses:** for record dates and ₹/share amounts you don't need an LLM. The [Corporate Actions Calendar](https://apify.com/guiltless_baluster/india-corporate-actions-calendar?utm_source=blog&utm_medium=llm-summaries-bse-pdfs) returns them as structured fields.

## Try it

Open the [BSE & NSE Corporate Announcements Feed](https://apify.com/guiltless_baluster/india-corporate-announcements?utm_source=blog&utm_medium=llm-summaries-bse-pdfs), tick **Include PDF text**, set `maxResults` to 20, and run it. You'll have the text of the last 20 BSE filings in your dataset in under a minute, ready to paste into the code above.
