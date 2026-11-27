---
layout: post
title: "BSE insider trading & SAST disclosures: build a promoter-buying tracker in Python"
description: "Track SEBI SAST disclosures (Reg 29, Reg 31 pledges, Reg 10 inter-se transfers) from BSE in Python: what each regulation means, real counts from two days of filings, and code that flags promoter buying and pledge changes."
---
When a promoter buys more of their own company's shares, or pledges them, the market finds out through a short PDF filed on BSE. These are SAST disclosures (SEBI Substantial Acquisition of Shares and Takeovers Regulations, 2011), and they're among the most-watched filings in Indian markets. Promoter buying is read as a vote of confidence. Fresh pledges are read as a warning sign.

The problem: BSE files them under one category with headlines like *"Disclosures under Reg. 29(2) of SEBI (SAST) Regulations, 2011"*, which tell you nothing about who bought or sold. This guide shows how to pull every SAST filing automatically, sort it by regulation, and flag the ones worth reading.

## What two days of SAST filings look like (real numbers)

We pulled BSE's **Insider Trading / SAST** category for 25 and 26 November 2026 with the [BSE & NSE Corporate Announcements Feed](https://apify.com/guiltless_baluster/india-corporate-announcements?utm_source=blog&utm_medium=insider-trading-sast-tracker). That came to **129 filings** in two trading days:

| Sub-category | Filings | What it means |
|---|---|---|
| Reg. 29(2) | **80** | Someone holding 5%+ (often a promoter) changed their stake by more than 2% since their last disclosure |
| Reg. 29(1) | 24 | Someone crossed the 5% threshold for the first time |
| Reg. 31(1)/31(2), 28(3) | 9 | Promoter **pledges** (encumbrance) created, released or invoked, and the reasons |
| Reg. 10(5)/10(6)/10(7) | 9 | Exempt acquisitions, mostly inter-se transfers between promoter-group members |
| Reg. 18(6) | 1 | Acquisitions during an open-offer period |
| Closure of trading window | 6 | Routine compliance notices, not trades |

Three things stand out:

1. **Reg. 29(2) dominates.** Six in ten filings are stake-change disclosures. That's where promoter buying and selling shows up.
2. **The same company files in bursts.** Swagtam Trading filed 8 SAST disclosures on 26 Nov alone, Harmony Capital 7 on 25 Nov, Balu Forge 6. One filing per acquirer or per tranche, so group by company before you alert.
3. **Pledge filings cluster.** All 9 pledge-related filings landed on 25 Nov, eight of them between 11:38 and 11:58 IST. Camlin Fine Sciences and Steelco Gujarat each filed a Reg. 31 disclosure plus a Reg. 28(3) "reasons for encumbrance" note within minutes.

## Step 1: pull every SAST filing for a date range

```bash
pip install apify-client
export APIFY_TOKEN=your_token   # console.apify.com → Settings → Integrations
```

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])

run = client.actor("guiltless_baluster/india-corporate-announcements").call(run_input={
    "exchanges": ["BSE"],
    "fromDate": "2026-11-25",
    "toDate": "2026-11-26",
    "categories": ["Insider Trading"],          # substring match on BSE's insider trading / SAST category
    "excludeKeywords": ["trading window"],       # drop compliance notices
    "maxResults": 1000,
})

rows = list(client.dataset(run["defaultDatasetId"]).iterate_items())
print(len(rows), "SAST filings")
```

Each row carries `companyName`, `bseScripCode`, `isin`, `headline`, `subCategory` (the regulation), `announcedAt` in IST and `attachmentUrl`, a direct link to the disclosure PDF. At **$2 per 1,000 announcements**, those two days cost about 25 cents.

## Step 2: classify by regulation

The `subCategory` field is consistent, so a few regexes do the job:

```python
import re
from collections import Counter

RULES = [
    ("pledge",          r"Reg\.\s*31|28\(3\)|encumbrance"),
    ("stake_change",    r"Reg\.\s*29\(2\)"),
    ("crossed_5pct",    r"Reg\.\s*29\(1\)"),
    ("inter_se",        r"Reg\.\s*10\("),
    ("open_offer",      r"Reg\.\s*18\("),
]

def classify(row):
    text = f'{row.get("subCategory") or ""} {row.get("headline") or ""}'
    for label, pattern in RULES:
        if re.search(pattern, text, re.I):
            return label
    return "other"

for r in rows:
    r["sastType"] = classify(r)

print(Counter(r["sastType"] for r in rows))
# Counter({'stake_change': 80, 'crossed_5pct': 24, 'pledge': 9, 'inter_se': 9, 'open_offer': 1})
```

## Step 3: was it a purchase or a sale?

The headline never says. The answer is in the PDF: the SEBI format has a section for **"Details of acquisition/sale"** and the filer states which. Read the PDF and look for the words:

```python
import io, requests
from pypdf import PdfReader   # pip install pypdf

HEADERS = {"User-Agent": "Mozilla/5.0", "Referer": "https://www.bseindia.com/"}

def direction(pdf_url):
    pdf = requests.get(pdf_url, headers=HEADERS, timeout=30).content
    text = " ".join((p.extract_text() or "") for p in PdfReader(io.BytesIO(pdf)).pages[:3]).lower()
    bought = sum(text.count(w) for w in ("acquisition", "acquired", "purchase", "bought"))
    sold = sum(text.count(w) for w in ("disposal", "sale of", "sold", "disposed"))
    if bought and not sold:
        return "BUY"
    if sold and not bought:
        return "SELL"
    return "CHECK"   # mixed wording or a scanned PDF: read it yourself
```

Treat this as a triage tool, not an oracle. The SEBI form prints both "acquisition" and "sale" as headings, so many filings will come back `CHECK`. The heuristic works best on covering letters that say *"acquired 50,000 equity shares through open market"*. Scanned PDFs return no text at all. Be polite to BSE: download only the filings you care about (Step 4) and keep a delay of a second or so between requests.

## Step 4: a promoter-buying watchlist alert

Most people don't need all 129 filings. They need the SAST filings for the 20–50 stocks they hold, plus any pledge news. Combine a scrip-code filter with alert mode so each disclosure reaches you once:

```python
run = client.actor("guiltless_baluster/india-corporate-announcements").call(run_input={
    "exchanges": ["BSE"],
    "daysBack": 1,
    "categories": ["Insider Trading"],
    "excludeKeywords": ["trading window"],
    "bseScripCodes": ["533758", "531162", "532644", "540762"],  # APL Apollo, Emami, JK Cement, Tube Investments
    "onlyNew": True,
    "stateKey": "sast-watchlist",
})

for r in client.dataset(run["defaultDatasetId"]).iterate_items():
    kind = classify(r)
    flag = "⚠️ PLEDGE" if kind == "pledge" else kind
    print(f'{r["announcedAt"][:16]} {r["companyName"]} [{flag}] {r["attachmentUrl"]}')
```

Schedule it every 15–30 minutes during market hours (Apify Schedules with cron `*/15 9-19 * * 1-5`, Asia/Kolkata) and forward the output to Telegram with the bot from our [Telegram alert guide](https://lawrekak.github.io/india-stock-filings-api/2026/11/19/telegram-stock-alert-bot-bse-nse.html), or to a sheet with the [Google Sheets guide](https://lawrekak.github.io/india-stock-filings-api/2026/11/19/bse-announcements-google-sheets.html). You pay only for new rows, so a 50-stock SAST watchlist costs pennies a month.

## Step 5: a market-wide "promoter activity" digest

To scan the whole market instead of a watchlist, run Step 1 once each evening for that day and group it:

```python
from collections import defaultdict

by_company = defaultdict(list)
for r in rows:
    by_company[(r["bseScripCode"], r["companyName"])].append(r["sastType"])

busy = sorted(by_company.items(), key=lambda kv: -len(kv[1]))
for (code, name), kinds in busy[:15]:
    print(f"{name} ({code}): {len(kinds)} filings, {Counter(kinds).most_common()}")
```

Companies with several stake-change filings on one day, or any pledge filing, go to the top of your reading list. Run `direction()` only on those.

## Tips and gotchas

- **Group before you alert.** One acquisition can produce several filings (one per acquirer, plus the company's own copy). Ten pings for one event will train you to ignore the channel.
- **Exclude trading-window notices.** They share the category but aren't trades. `excludeKeywords: ["trading window"]` removes them.
- **Inter-se transfers aren't buying.** Reg. 10 filings usually move shares between promoter-group entities, often for estate planning. Don't count them as conviction buys.
- **Pledges deserve their own channel.** A pledge invocation (lender selling pledged shares) can move a small cap hard. Route `pledge` rows to a separate, high-priority alert.
- **Check the PDF for the numbers.** Shares bought, price and post-transaction holding % live only in the attachment.

## FAQ

**Is this the same as SEBI insider trading (PIT) disclosures?** Not exactly. In our two-day sample, every row in this BSE category was a SAST disclosure or a trading-window notice. Designated-person trades under the PIT Regulations are reported separately, so treat this feed as the SAST and pledge view.

**Does it cover NSE?** BSE is the reliable source from cloud servers, and nearly every NSE company is dual-listed, so SAST filings show up on BSE too. More in [NSE corporate announcements in Python](https://lawrekak.github.io/india-stock-filings-api/2026/11/20/nse-corporate-announcements-python.html).

**What about dividends and bonus issues?** Different feed: our [India Corporate Actions & Results Calendar](https://apify.com/guiltless_baluster/india-corporate-actions-calendar?utm_source=blog&utm_medium=insider-trading-sast-tracker) lists upcoming ex-dates with ₹/share.

---

*Not affiliated with BSE, NSE or SEBI. Data comes from public exchange announcement pages. Nothing here is investment advice.*
