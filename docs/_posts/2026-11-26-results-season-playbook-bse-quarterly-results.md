---
layout: post
title: "Results season playbook: get every BSE quarterly result filing the minute it lands"
description: "How to catch every BSE quarterly financial results filing in real time during results season with Python: filter by category, alert mode, a 5-minute schedule, and real numbers from the 14 Nov deadline day."
---
Four times a year, Indian listed companies file their quarterly results in a rush. The SEBI deadline for the September quarter was **14 November**, and on that Saturday BSE's announcement page turned into a firehose. If you run an alert channel, cover small caps, or trade on results, the question isn't *whether* you can get the filings. It's whether you see the one you care about within minutes, or find it the next morning buried under 500 others.

This guide is a practical playbook for the next results season (the December quarter, deadline mid-February 2027): what deadline day actually looks like, why keyword filters miss results, and a small Python setup that pushes every results filing to you within ~5 minutes of BSE publishing it.

## What deadline day looks like (real numbers)

We pulled every BSE announcement in the **Result** category for 14 Nov 2026 using the [BSE & NSE Corporate Announcements Feed](https://apify.com/guiltless_baluster/india-corporate-announcements?utm_source=blog&utm_medium=results-season-playbook), capped at 500 rows. The 500 most recent filings alone covered **15:11 to 23:57 IST**, so the full day was larger still. By hour:

| Hour (IST) | Results filings |
|---|---|
| 15:11–16:00 | 49 |
| 16:00–17:00 | 77 |
| 17:00–18:00 | **111** |
| 18:00–19:00 | 94 |
| 19:00–20:00 | 61 |
| 20:00–21:00 | 46 |
| 21:00–22:00 | 26 |
| 22:00–23:00 | 21 |
| 23:00–24:00 | 15 |

Three lessons:

1. **Most results land after market close.** Boards meet in the afternoon, and the filing follows the meeting. The busiest hour was 17:00–18:00, close to two filings a minute.
2. **It runs late.** More than 100 results came in after 20:00 and the last ones arrived three minutes before midnight. A cron job that runs "once in the evening" misses a big slice.
3. **Manual refreshing doesn't scale.** At peak, a new results filing appears every 30–40 seconds. Refresh BSE's page by hand and you'll miss things.

## Why keyword filters miss results

The obvious approach is to search headlines for "financial results". Look at real headlines from the same evening, all filed under the Result category:

- *"Unaudited Standalone Financial Results For Quarter And Half Yearly Ended 30.09.2026 Along With LRR Thereon"* (Sparc Electrex)
- *"Un Audited Financial Results For The QE Sept 2026"* (Cindrella Financial Services)
- *"Outcome Of Board Meeting Held On Saturday, November 14, 2026"* (Alufluoride)
- *"Intimation In Terms Of Regulation 30 And 33 Of SEBI (Listing Obligations And Disclosure Requirements) Regulations, 2015"* (Aanchal Ispat)

The last two don't contain the word "results" at all, and "Un Audited" with a space breaks naive matching too. Companies choose a **category** when they file, though, and that field is far more reliable than the headline. So filter on `category = Result` first and use keywords only to narrow further (for example to your watchlist).

## Step 1: a one-off pull of results for a day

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
    "fromDate": "2026-11-14",
    "toDate": "2026-11-14",
    "categories": ["Result"],
    "maxResults": 2000,
})

rows = list(client.dataset(run["defaultDatasetId"]).iterate_items())
print(len(rows), "results filings")
for r in rows[:5]:
    print(r["announcedAt"][11:16], r["bseScripCode"], r["companyName"], "|", r["attachmentUrl"])
```

Every row has `companyName`, `bseScripCode`, `isin`, `headline`, `category`, `announcedAt` (IST, ISO 8601) and `attachmentUrl`, a direct link to the results PDF. Pricing is **$2 per 1,000 announcements**, so the 500 rows above cost $1.00. A full deadline day is a couple of dollars.

## Step 2: alert mode, only new filings

For live monitoring you don't want the whole day every time. Turn on `onlyNew`: the actor remembers what it already delivered (per `stateKey`) and returns only filings that appeared since the last run. You're charged only for those new rows.

```python
run = client.actor("guiltless_baluster/india-corporate-announcements").call(run_input={
    "exchanges": ["BSE"],
    "daysBack": 1,
    "categories": ["Result"],
    "onlyNew": True,
    "stateKey": "results-season",
})

new_rows = list(client.dataset(run["defaultDatasetId"]).iterate_items())
for r in new_rows:
    print(f'{r["announcedAt"][11:16]}  {r["companyName"]}: {r["attachmentUrl"]}')
```

Use a different `stateKey` for each schedule (one for "all results", one for "my watchlist") so they don't share memory.

## Step 3: schedule it every 5 minutes

Two easy options:

- **Apify Schedules (no server):** save the input above as a Task in the Apify Console, then create a Schedule with cron `*/5 9-23 * * *` in the Asia/Kolkata timezone. Add a webhook or integration (Telegram, Slack, email, Google Sheets) to forward the new rows.
- **Your own cron:** run the Python above from a small VM or GitHub Actions every 5 minutes and push to wherever you already get alerts. Our [Telegram alert bot guide](https://lawrekak.github.io/india-stock-filings-api/2026/11/19/telegram-stock-alert-bot-bse-nse.html) has the sending code.

Cost check: a whole results season (roughly 4,000–5,000 results filings on BSE) costs about $8–10 in announcements, plus a fraction of a cent per run. Filter to a 50-stock watchlist and it's pennies.

## Step 4: narrow to your watchlist

Add `bseScripCodes` and you only get (and pay for) the companies you follow:

```python
"bseScripCodes": ["500325", "532540", "500209", "543320"],  # Reliance, TCS, Infosys, Eternal (Zomato)
"categories": ["Result"],
"onlyNew": True,
"stateKey": "my-watchlist-results",
```

## Step 5: know who reports this week (results calendar)

Real-time alerts tell you when a result lands. For planning, you also want to know who's *scheduled* to report. Companies have to announce their results board meeting in advance, and our companion [India Corporate Actions & Results Calendar](https://apify.com/guiltless_baluster/india-corporate-actions-calendar?utm_source=blog&utm_medium=results-season-playbook) turns that into a list:

```python
cal = client.actor("guiltless_baluster/india-corporate-actions-calendar").call(run_input={
    "mode": "resultsCalendar",
    "daysAhead": 7,
})
for m in client.dataset(cal["defaultDatasetId"]).iterate_items():
    print(m["meetingDate"], m["bseScripCode"], m["companyName"])
```

Run the calendar on Monday morning to see the week ahead, then let the 5-minute alert catch each filing as it lands.

## A results-season checklist

- [ ] Filter on **category = Result**, not headline keywords.
- [ ] Use **alert mode** (`onlyNew` + a `stateKey`) so each filing reaches you once.
- [ ] Schedule every **5 minutes until 23:59 IST**. Deadline-day filings run past 23:30.
- [ ] Keep the **PDF link** in the alert, because the headline often says nothing ("Outcome of Board Meeting").
- [ ] Pull the **results calendar** weekly to know who's due.
- [ ] Mid-February 2027: the December-quarter deadline. Test your pipeline the week before.

## FAQ

**Does this cover NSE too?** The actor supports NSE, but NSE blocks most cloud IPs, so BSE is the reliable source. Almost every NSE-listed company is also on BSE. See [what works from the cloud for NSE](https://lawrekak.github.io/india-stock-filings-api/2026/11/20/nse-corporate-announcements-python.html).

**How fast is it?** As fast as your schedule. With a 5-minute schedule, a filing reaches you within ~5 minutes of appearing on BSE.

**Can I get the numbers (revenue, profit) out of the PDF?** Not yet as structured fields. The `attachmentUrl` points straight at the PDF, so you can parse it yourself or feed it to an LLM. A guide on that is coming.

---

*Not affiliated with BSE or NSE. Data comes from public exchange announcement pages.*
