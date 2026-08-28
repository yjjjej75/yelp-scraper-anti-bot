# Yelp Scraper Complete Guide: How to Scrape Yelp Business Data & Reviews Without Getting Blocked — Python Setup, Anti-Bot Bypass, Pagination, and Plan Pricing Compared (With ScraperAPI Tutorial)

If you've ever tried to build a **yelp scraper**, you already know the painful part isn't writing the parsing code. It's the moment your script runs for ten minutes, returns 200 OK three times, then suddenly starts getting 403s, CAPTCHA walls, or empty HTML where the business listings used to be. Yelp has quietly become one of the harder public-directory sites to scrape, and the people in r/webscraping complaining about it aren't exaggerating.

This guide walks through what actually works right now for scraping Yelp — search results, business details, and reviews — and where a proxy-and-rendering layer like ScraperAPI fits into the picture. I'll keep it practical: what data you can get, why Yelp blocks you, how to structure a scraper that survives, and which plan makes sense depending on how much you're pulling.

## Why People Scrape Yelp in the First Place

Yelp is essentially a constantly updated database of local business reality. Every listing carries a name, address, phone, categories, hours, price range, rating, review count, and a pile of customer reviews. For anyone doing local SEO, lead generation, market research, or competitive monitoring, that's a goldmine you can't easily get anywhere else at this granularity.

A few real use cases that come up over and over:

- **Lead generation**: pulling all plumbers, dentists, or restaurants in a metro area, then qualifying them by rating, review count, or whether they have a website.
- **Competitive monitoring**: tracking how a competitor's rating and review sentiment drift over months.
- **Market research**: comparing business density, price tiers, and review volume across neighborhoods or cities.
- **Reputation management**: watching your own locations and surfacing new reviews before they spiral.
- **LLM pipelines**: feeding cleaned Yelp data into a model to summarize trends, classify sentiment, or generate outreach copy.

The official Yelp Fusion API exists, but it's deliberately limited — it returns only 3 reviews per business, restricts data caching to 24 hours, and prohibits building competing directories. For anything beyond a lookup widget, scraping is the path people actually take.

## What Makes Yelp Hard to Scrape

Here's the honest part most tutorials skip. Yelp doesn't just politely ask you not to scrape — it actively fights you. The challenges stack up:

**Anti-bot protection.** Yelp runs rate limiting, IP blacklisting, behavioral analysis, and CAPTCHA challenges. A handful of requests from a fresh datacenter IP will often get a 403 or a CAPTCHA wall within minutes. Reddit threads from r/webscraping are full of people reporting that scrapers that worked last month suddenly return nothing.

**Dynamic JavaScript content.** Reviews especially are loaded dynamically as you scroll. A plain `requests.get()` returns HTML without the review text. You either need a headless browser or a rendering API, or you need to reverse-engineer the hidden GraphQL endpoint that powers the review pagination — which works, but breaks whenever Yelp changes their internal API shape.

**Pagination and offset logic.** Search results paginate with `&start=10`, `&start=20`. Reviews paginate through a base64-encoded offset passed to a GraphQL endpoint at `/gql/batch`. Get the encoding wrong and you get the same first page forever.

**Fragile CSS selectors.** Yelp's class names look like `y-css-14xwok2` — they're auto-generated and change without warning. A scraper that worked in January can be dead by March without Yelp announcing anything.

**Legal gray area.** Yelp's Terms of Service explicitly prohibit scraping. The hiQ v. LinkedIn case made public-data scraping more defensible in the U.S., but Yelp has been more aggressive than most platforms in enforcing its terms. For commercial use at scale, talking to a lawyer isn't optional — it's the responsible move.

So the realistic question isn't "can I scrape Yelp with a 30-line Python script." It's "can I scrape Yelp reliably at the volume I need without spending more time fighting blocks than building product." That's where a managed scraping API earns its keep.

## Where ScraperAPI Fits Into a Yelp Scraper

ScraperAPI isn't a Yelp-specific scraper — it's a proxy, rendering, and anti-bot layer that sits between your script and Yelp. You send it a URL, it handles proxy rotation, CAPTCHA solving, JavaScript rendering, and retries, then hands you back the HTML (or markdown, or structured JSON for certain domains). Your parsing logic stays the same; the infrastructure problem disappears.

For Yelp specifically, the pieces that matter are:

- **Proxy rotation** across a large IP pool, so a single blocked IP doesn't kill your run.
- **JavaScript rendering** via `render=true` or the Render Instruction Set, which lets you scroll the page, wait for selectors, and trigger dynamic review loading without running a full Selenium or Playwright setup yourself.
- **CAPTCHA handling** for Cloudflare, Datadome, and PerimeterX-style challenges.
- **Geotargeting** so you can pull Yelp results as seen from a specific country or city — useful when Yelp shows different listings to different regions.
- **Markdown output** (`output_format=markdown`), which gives you clean text instead of raw HTML — surprisingly useful when you're feeding Yelp data into an LLM for summarization.

The credit model matters here. A standard page costs 1 credit. JavaScript rendering costs 10. Premium proxies cost 10–25. Sites behind Cloudflare/Datadome/PerimeterX add 10 credits per successful bypass. So a Yelp search page with `render=true` runs you 10 credits per request, and a business page with the Render Instruction Set (scroll, wait, render) costs the same. The Domain Cost Estimator in the dashboard tells you the exact cost per URL before you commit.

👉 [Start with 1,000 free API credits and test against your actual Yelp targets](https://www.scraperapi.com/?fp_ref=coupons)

## A Practical Yelp Scraper in Python

Here's the shape of a working scraper. The full code lives in ScraperAPI's tutorial, but the structure is what matters — once you understand it, you can adapt it to any directory site.

**Step 1: Set up the API client.**

python
import requests
from bs4 import BeautifulSoup

API_KEY = "YOUR_API_KEY"
BASE_URL = f"https://api.scraperapi.com/?api_key={API_KEY}&url="


Every request to Yelp gets routed through ScraperAPI. You never hit Yelp directly.

**Step 2: Scrape search results.**

python
def scrape_yelp_search(query, location):
    url = f"https://www.yelp.com/search?find_desc={query}&find_loc={location}"
    response = requests.get(BASE_URL + url, params={"premium": "true"})
    soup = BeautifulSoup(response.text, "html.parser")
    businesses = soup.find_all("h3", class_="y-css-14xwok2")
    results = []
    for biz in businesses:
        name = biz.text.strip()
        link = biz.find("a")["href"] if biz.find("a") else None
        full_link = f"https://www.yelp.com{link}" if link else "N/A"
        results.append({"name": name, "link": full_link})
    return results


The `premium=true` parameter enables JS rendering, which Yelp needs for parts of the search page.

**Step 3: Scrape business details.** Each business page has the rating, review count, address, and hours. You parse them with BeautifulSoup — the rating lives in a `<span class="y-css-1jz061g">`, the review count in an `<a class="y-css-1x1e1r2">`, the address in an `<address>` tag. Add retries with exponential backoff, because even with proxies, some pages will time out.

**Step 4: Scrape reviews with the Render Instruction Set.** This is the part that breaks most DIY scrapers. Reviews load as you scroll, so you need to:

1. Wait for the first review element (`li.y-css-1sqelp2`) to appear.
2. Scroll to the bottom to trigger more reviews.
3. Wait 10 seconds for them to load.
4. Parse the review text from `<p class="comment__09f24__D0cxf y-css-1wfz87z">`.
5. Increment `&start=10`, `&start=20`, and repeat.

ScraperAPI's Render Instruction Set lets you define this as JSON:

python
instruction_set = json.dumps([
    {"type": "wait_for_selector", "selector": {"type": "css", "value": "li.y-css-1sqelp2"}},
    {"type": "scroll", "direction": "y", "value": "bottom"},
    {"type": "wait", "value": 10}
])


You pass it via headers, and ScraperAPI's headless browser does the scrolling and waiting for you. No Selenium, no Playwright, no managing a browser farm.

**Step 5: Save and use the data.** Dump everything to CSV with pandas, or push it into a database. From there it's just data — feed it to an LLM for sentiment analysis, drop it into a CRM for outreach, or aggregate it for market reports.

## Turning Yelp Pages Into LLM-Ready Data

One of the more interesting patterns right now is using ScraperAPI's `output_format=markdown` to skip HTML parsing entirely. Instead of fighting CSS selectors, you ask for the page as clean markdown text and hand it straight to a model like Gemini.

python
payload = {
    "api_key": API_KEY,
    "output_format": "markdown",
    "url": "https://www.yelp.com/search?find_desc=Pizza&find_loc=New+York"
}
response = requests.get("https://api.scraperapi.com", params=payload)


The response comes back as readable text — business names, ratings, review counts, snippets — without you writing a single selector. From there, a prompt like "extract the top 3 restaurants with rating, review count, address, and standout features" gives you structured output in one call.

This trades precision for speed. If you need every field exactly right, parse the HTML. If you need a quick summary or a lead list with the basics, markdown + LLM gets you there in a fraction of the code.

## Common Yelp Scraping Mistakes (and How to Avoid Them)

**Mistake 1: Hammering Yelp from one IP.** This is the fastest way to get blocked. Even with proxies, you need random delays — 3 to 7 seconds between requests is a reasonable starting point. ScraperAPI handles rotation, but pacing is still on you.

**Mistake 2: Trusting CSS class names.** Those `y-css-*` classes change. Use structural selectors where possible — find by tag name, by text content, by attribute — and fall back to class names only when nothing else works. The Scrapfly approach of matching by text (`//a[contains(text(),"Get Directions")]`) is more robust than matching by class.

**Mistake 3: Ignoring the hidden GraphQL endpoint for reviews.** If you're scraping reviews by rendering every page and scrolling, you're burning 10 credits per page when you could be hitting the GraphQL endpoint at `/gql/batch` directly for 1 credit per page. The tradeoff is that the GraphQL payload structure changes when Yelp updates their frontend, so it requires maintenance.

**Mistake 4: Not setting a `max_cost` parameter.** ScraperAPI lets you cap the credit cost per request. Without it, a single request to a heavily-protected page can burn 25+ credits before you notice. Set it on every call.

**Mistake 5: Assuming Yelp's ToS doesn't matter.** It does. For personal projects and research, the risk is low. For commercial products that republish reviews or build a competing directory, the legal exposure is real. Use the Fusion API where it fits, scrape responsibly, and talk to a lawyer before scaling anything commercial.

## ScraperAPI Plans: Which One Fits a Yelp Scraper

The right plan depends entirely on how many Yelp pages you're pulling and how many need JavaScript rendering. Here's the full current lineup:

| Plan | Monthly Price | Annual Price (per mo) | API Credits / Month | Concurrent Threads | Key Features | Get Started |
| --- | --- | --- | --- | --- | --- | --- |
| **Free** | $0 | $0 | 1,000 (+5,000 in first 7 days) | 5 | Testing, basic validation | [Start Free](https://www.scraperapi.com/?fp_ref=coupons) |
| **Hobby** | $49/mo | $44.10/mo | 100,000 | 20 | US & EU geotargeting, ultra premium crawler access | [Get Hobby](https://www.scraperapi.com/?fp_ref=coupons) |
| **Startup** | $149/mo | ~$134/mo | 1,000,000 | 50 | Standard + country-level geotargeting | [Get Startup](https://www.scraperapi.com/?fp_ref=coupons) |
| **Business** | $299/mo | ~$269/mo | 3,000,000 | 100 | Premium residential proxies, priority support | [Get Business](https://www.scraperapi.com/?fp_ref=coupons) |
| **Professional** | ~$475+/mo | ~$427+/mo | 5,000,000 | 200 | Pay-As-You-Go overflow, high-volume scraping | [Get Professional](https://www.scraperapi.com/?fp_ref=coupons) |
| **Enterprise** | Custom | Custom | 10,000,000+ | Custom | Dedicated account manager, SLA, custom infrastructure | [Request Enterprise Quote](https://www.scraperapi.com/?fp_ref=coupons) |

A few notes that matter for Yelp specifically:

- **Free plan** is enough to test that your scraper works against real Yelp URLs. 1,000 credits gets you about 100 rendered Yelp pages — enough to validate the pipeline, not enough to run it.
- **Hobby** covers a solo developer pulling a few hundred business pages a day. With 100,000 credits and Yelp's rendered pages costing 10 credits each, you're looking at roughly 10,000 rendered pages per month — fine for monitoring a handful of niches or cities.
- **Startup** is the sweet spot for most real projects. 1,000,000 credits means ~100,000 rendered Yelp pages, and 50 concurrent threads means a full city's worth of business pages finishes in hours, not days.
- **Business** is where you go when Yelp is fighting back hard — premium residential proxies matter when datacenter IPs start getting blacklisted, which they will at scale.
- **Professional and Enterprise** include Pay-As-You-Go, so if you blow through your credits mid-month, you keep scraping at a fixed per-credit rate instead of hitting a wall.

Annual billing saves roughly 10% across every tier and locks in your rate for 12 months. There's a 7-day money-back window on new subscriptions, so you can test a higher tier aggressively before committing.

👉 [Compare all plans and start a 7-day trial with 5,000 credits](https://www.scraperapi.com/?fp_ref=coupons)

## How to Pick the Right Plan for Your Yelp Project

A practical way to think about it:

1. **Just testing feasibility?** Start with the free 1,000-credit tier. Run your actual Yelp target URLs through the Domain Cost Estimator before assuming any plan's credit count will cover your real usage. A plan with "100,000 credits" doesn't mean 100,000 pages — with rendering, it's closer to 10,000.

2. **Scraping mostly standard pages** (search results without rendering, business detail pages where the data is in the initial HTML)? Hobby or Startup will stretch much further than the credit number suggests, since standard pages cost 1 credit each.

3. **Scraping reviews with JS rendering?** Budget for 10 credits per page. On Startup with 1,000,000 credits, you're looking at ~100,000 rendered review pages per month. Still plenty for most use cases, but plan accordingly.

4. **Targets sitting behind aggressive anti-bot?** Factor in the +10 credit surcharge per successful bypass, and consider Business or Professional where Pay-As-You-Go protects you from a sudden plan upgrade when Yelp tightens its defenses mid-month.

5. **Running production infrastructure at scale?** Professional, Advanced, or a custom Enterprise plan gives you the concurrency and PAYG flexibility to avoid getting capped mid-cycle.

## What's Included on Every Paid Plan

One thing that consistently shows up in third-party reviews: ScraperAPI doesn't gate core anti-bot features behind the top tiers. Every paid plan includes:

- Automatic proxy rotation across a large IP pool
- JavaScript rendering for dynamic pages
- CAPTCHA handling for common bot-protection systems
- Structured data endpoints for select targets
- SDKs for Python, JavaScript, Ruby, PHP, and Node.js
- A scheduling tool (DataPipeline) for recurring scrape jobs

This matters because some competitors reserve JS rendering or CAPTCHA bypass for their highest tier, which makes an entry-level plan look cheap on paper while being functionally useless for a site like Yelp that needs rendering.

## Where ScraperAPI Falls Short

No honest review skips the downsides:

- **Entry price isn't the cheapest.** At $49/month for the lowest paid tier, it sits in the same range as ScrapingBee and Oxylabs rather than undercutting them.
- **Credits don't roll over.** Unused credits at the end of a billing cycle expire. Inconsistent usage means paying for capacity you don't fully use some months.
- **Geolocation on entry tiers is limited.** Lower plans are restricted to US and EU, with broader country-level geotargeting reserved for Business and above.
- **Reliability can be inconsistent on certain targets.** Smooth for stretches, then intermittent timeouts — a fairly common pattern across the credit-based scraping API category, not unique to ScraperAPI.

If your use case is highly latency-sensitive or you need broad geolocation on a budget plan, weigh these tradeoffs against the convenience of the single-endpoint model.

## Yelp Scraping FAQ

**Is scraping Yelp legal?** Public-data scraping is generally defensible in the U.S. after hiQ v. LinkedIn, but Yelp's ToS explicitly prohibits it. For personal research, the risk is low. For commercial use that republishes reviews or builds a competing directory, the legal exposure is real. Talk to a lawyer before scaling.

**How do I scrape Yelp without getting blocked?** Use a proxy-rotation layer (ScraperAPI, Bright Data, or similar), introduce random delays between requests, limit request volume, rotate user agents, and monitor failure rates. Even with all of this, Yelp will occasionally block you — the question is how fast you recover, not whether it happens.

**Does Yelp block scrapers?** Yes, aggressively. Rate limiting, IP blacklisting, CAPTCHAs, behavioral analysis, and dynamic JS content are all in play. Simple scripts get blocked within minutes.

**What's the best tool for scraping Yelp?** Depends on your needs. For developers who want control over extraction, ScraperAPI as a proxy/rendering layer plus your own Python parser is the most flexible. For no-code users, Apify, Bright Data, and lobstr.io offer prebuilt Yelp scrapers — though reliability varies, and several showed 30%+ failure rates in independent tests.

**Are there alternatives to scraping?** The Yelp Fusion API is the official path, but it's limited to 3 reviews per business and strict usage terms. Google Maps Places API offers similar local business data with up to 5 reviews per business and is generally more permissive.

## The Bottom Line

Building a **yelp scraper** that actually works comes down to two things: handling the anti-bot infrastructure so you don't spend your week fighting 403s, and writing parsing logic that survives Yelp's frequent frontend changes. ScraperAPI solves the first problem cleanly — proxy rotation, JS rendering, CAPTCHA handling, and the Render Instruction Set for scrolling review pages are exactly what Yelp demands. The second problem is on you, but the markdown output mode and the option to hit Yelp's hidden GraphQL endpoint give you two solid paths.

Start with the free 1,000 credits, run your real Yelp URLs through the Domain Cost Estimator, and see what your actual cost per page looks like before committing to a plan. That number tells you more than any pricing table ever will.

👉 [Get 1,000 free API credits and test ScraperAPI against your own Yelp targets](https://www.scraperapi.com/?fp_ref=coupons)
