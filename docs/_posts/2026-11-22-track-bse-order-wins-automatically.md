---
layout: post
title: "Track order wins on BSE automatically: keyword list + real example output"
description: "A tested keyword list for catching BSE order win announcements (contracts, LoAs, work orders) in Python, the noise to filter out, and real output from one week of filings."
---
Order wins are among the most-watched announcements on BSE. A small-cap EPC company announcing a ₹300 crore contract can move 5–10% in minutes, and the announcement usually lands on BSE before it reaches the news apps. If you trade on it, research it, or run an alert channel, you want those filings the moment they appear, and only those filings.

The hard part isn't fetching announcements. It's the **filter**. Search BSE for "order" and half of what comes back is court orders, NCLT orders, tax orders and "Intimation of Orders Passed". This guide gives you a keyword list we tested on a real week of filings, the noise patterns to drop, and a short Python script that turns it into a clean order-win feed.

## What a week of BSE order announcements looks like

We ran a broad keyword search over five days of BSE filings (19–22 Nov 2026). It returned **60 announcements**. Sorted by hand:

| Bucket | Count | Examples |
|---|---|---|
| BSE's standard order-win headline | 32 | RailTel, Texmaco Rail, Schneider Electric Infrastructure, Ashoka Buildcon, EMS, Rossell Techsys |
| Free-text order wins | 5 | *"Jupiter Wagons Limited Secures Repeat Order Worth Over INR 128 Crore From JSW (South) Rail Logistics"*, *"Adani Energy Solutions Receives LOA For 2500 MW…"*, ACME Solar's 50 MW GUVNL auction win |
| Noise | 23 | "Intimation Of Orders Passed" (five filings from one company in ten minutes), schemes of arrangement, a CIRP notice, investor presentations, an appeal against a PF order |

Two things stand out.

**1. Most real order wins use BSE's standard headlines.** Since SEBI's LODR Regulation 30 sub-categories were introduced, companies pick a category when they file, and BSE generates headlines like:

- `Announcement under Regulation 30 (LODR)-Award_of_Order_Receipt_of_Order`
- `Announcement under Regulation 30 (LODR) - Bagging/receiving of order(s) or contract(s)`
- `Announcement under Regulation 30 (LODR) - Awarding of order(s) or contract(s)`

Matching these exact strings is the most precise filter you can get. Note the third one: *awarding* usually means the listed company gave a contract to someone else, so treat it separately from wins.

**2. The big ones often use free text.** Large companies tend to write their own headline ("Secures Landmark Order", "Receives LOA", "Wins 50 MW"). If you only match standard headlines, you'll miss the filings that move prices most.

So you need both: exact-phrase matching for the standard headlines, plus a keyword pass for free text, minus a noise list.

## The keyword list

**Include (any match):**

```
order, award, contract, LoA, letter of acceptance, letter of intent,
work order, purchase order, bagging, secures, wins, bags
```

**Exclude (any match):**

```
trading window, newspaper, court order, orders passed, NCLT, tribunal,
penalty, show cause, appeal, GST, income tax, scheme of arrangement,
insolvency, CIRP, investor presentation, earnings call
```

"Wins" and "secures" alone are noisy ("secures approval", "wins award for CSR"), which is why the script below scores free-text matches instead of accepting them blindly.

## Step 1: fetch candidate announcements

We use the [BSE & NSE Corporate Announcements Feed](https://apify.com/guiltless_baluster/india-corporate-announcements?utm_source=blog&utm_medium=bse-order-wins) so we don't have to deal with BSE's single-day date limit and the 403s it returns to cloud servers. It does the first, broad keyword filter server-side, so you only pay for candidates (**$2 per 1,000 announcements**; a week of order candidates is about 60 rows, roughly 12 cents).

```bash
pip install apify-client
```

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("guiltless_baluster/india-corporate-announcements").call(run_input={
    "exchanges": ["BSE"],
    "daysBack": 5,
    "includeKeywords": ["order", "award", "contract", "LoA", "letter of intent",
                        "letter of acceptance", "work order", "bagging", "secures", "wins"],
    "excludeKeywords": ["trading window", "newspaper", "court order", "orders passed",
                        "NCLT", "tribunal", "penalty", "show cause", "appeal",
                        "scheme of arrangement", "insolvency", "CIRP"],
    "maxResults": 500,
})
items = list(client.dataset(run["defaultDatasetId"]).iterate_items())
print(len(items), "candidates")
```

Each item has `companyName`, `bseScripCode`, `headline`, `details`, `category`, `announcedAt` (IST) and `attachmentUrl`, a direct link to the filing PDF with the order value and client.

## Step 2: classify into wins, awards and noise

```python
import re

STANDARD_WIN = re.compile(
    r"award_of_order_receipt_of_order|bagging/receiving of order", re.I)
STANDARD_AWARDING = re.compile(r"awarding of order", re.I)
FREE_TEXT_WIN = re.compile(
    r"\b(secures?|wins?|bags?|receives?|bagged|won)\b.*\b(order|contract|loa|letter of (intent|acceptance)|mw)\b"
    r"|\border worth\b|\bwork order\b|\bpurchase order\b", re.I)
NOISE = re.compile(
    r"orders passed|court|nclt|tribunal|penalty|show cause|appeal|gst|income tax|"
    r"scheme of arrangement|insolvency|cirp|investor presentation|earnings call|"
    r"trading window|newspaper|change of company name", re.I)

def classify(a):
    text = f"{a['headline']} {a.get('details') or ''}"
    if NOISE.search(text):
        return "noise"
    if STANDARD_WIN.search(text):
        return "win"
    if STANDARD_AWARDING.search(text):
        return "awarding"
    if FREE_TEXT_WIN.search(text):
        return "win"
    return "check"   # generic 'Regulation 30 disclosure': open the PDF

for a in items:
    a["bucket"] = classify(a)
```

The `check` bucket matters. Headlines like *"Disclosure Under Regulation 30 Of The SEBI (LODR) Regulations, 2015"* sometimes hide an order win. Send those to a human, or to an LLM with the PDF text, rather than throwing them away.

## Step 3: de-duplicate and print the feed

Companies often file the same order twice (a correction, or one filing per exchange segment). We saw Raksan Transformers file three order announcements in two hours, and Ecoboard and Ameenji Rubber file twice each. Keep one per company per hour:

```python
from datetime import datetime

seen, feed = set(), []
for a in sorted(items, key=lambda x: x["announcedAt"]):
    if a["bucket"] != "win":
        continue
    hour = datetime.fromisoformat(a["announcedAt"]).strftime("%Y-%m-%d %H")
    key = (a["bseScripCode"], hour)
    if key in seen:
        continue
    seen.add(key)
    feed.append(a)

for a in feed:
    print(f"{a['announcedAt'][:16]}  {a['companyName'][:38]:38}  {a['attachmentUrl']}")
```

Real output (trimmed):

```
2026-11-20T09:04  Jupiter Wagons Ltd                      https://www.bseindia.com/xml-data/corpfiling/AttachLive/....pdf
2026-11-20T12:35  EMS Ltd                                 https://www.bseindia.com/xml-data/corpfiling/AttachLive/....pdf
2026-11-20T14:50  Kirloskar Brothers Ltd-$                https://www.bseindia.com/xml-data/corpfiling/AttachLive/....pdf
2026-11-20T14:58  Schneider Electric Infrastructure Ltd   https://www.bseindia.com/xml-data/corpfiling/AttachLive/....pdf
2026-11-21T12:05  Adani Energy Solutions Ltd              https://www.bseindia.com/xml-data/corpfiling/AttachLive/....pdf
2026-11-21T16:20  Texmaco Rail & Engineering Ltd          https://www.bseindia.com/xml-data/corpfiling/AttachLive/....pdf
2026-11-22T11:59  ACME Solar Holdings Ltd                 https://www.bseindia.com/xml-data/corpfiling/AttachLive/....pdf
2026-11-22T13:10  RailTel Corporation of India Ltd        https://www.bseindia.com/xml-data/corpfiling/AttachLive/....pdf
```

Order wins come in all week, including weekends: RailTel and ACME Solar both filed on a Sunday.

## Step 4: make it real-time

Turn on alert mode so each run returns only announcements you haven't seen:

```python
run_input = {
    "exchanges": ["BSE"],
    "daysBack": 1,
    "onlyNew": True,
    "stateKey": "order-wins",
    "includeKeywords": [...],   # same lists as above
    "excludeKeywords": [...],
}
```

Then schedule it in Apify (**Schedules → every 10 minutes**, market hours plus evenings, since many orders are filed after 6 pm). With `onlyNew`, a full day of order-win polling is usually 10–20 billed rows, a few cents a day.

From there, pipe the `win` bucket wherever you need it:

- **Telegram**: see [Build a Telegram alert bot for BSE results & order wins]({{ site.baseurl }}{% post_url 2026-11-19-telegram-stock-alert-bot-bse-nse %})
- **Google Sheets** for a running order book: see [BSE announcements into Google Sheets]({{ site.baseurl }}{% post_url 2026-11-19-bse-announcements-google-sheets %})

## Going further

- **Order value.** The amount is almost always in the PDF, not the headline. A regex like `(?:Rs\.?|INR|₹)\s*([\d,\.]+)\s*(crore|cr|lakh)` on the PDF text gets most of them.
- **Watchlist only.** Add `bseScripCodes: ["533326", "543265"]` to track order wins for your own holdings.
- **Dividends and splits** are a different data source on BSE. For those, use the companion [India Corporate Actions & Results Calendar](https://apify.com/guiltless_baluster/india-corporate-actions-calendar?utm_source=blog&utm_medium=bse-order-wins) and our [corporate actions calendar guide]({{ site.baseurl }}{% post_url 2026-11-21-india-corporate-actions-calendar-dividends-bonus-splits %}).

*Not investment advice. Data comes from public BSE announcement pages; not affiliated with BSE.*
