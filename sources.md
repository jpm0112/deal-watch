# Sources

Sites the routine checks. The **Access** column is the design-critical one:
it says how the routine can actually read the page, and it's the difference
between a real result and a silent zero.

All entries below were tested with a real headless browser on **2026-08-02**
via [`probe.js`](probe.js). Re-run it whenever a source starts returning
nothing — retailers change markup and bot rules without warning.

- **WORKS** — a real browser gets prices back. Use it.
- **THIN** — page loads but few prices found; selector or URL needs work.
- **BLOCKED** — 403/CAPTCHA. Treat any "no results" here as *unproven*,
  never as "no deals."
- **URL WRONG** — my search URL 404'd. Not a blocking verdict; unverified.

Every domain here must also be in the cloud environment's **Allowed domains**
list, or the request dies with `403 host_not_allowed`.

---

## Confirmed working — the routine's roster

| Site | Domain | Prices seen | Notes |
|---|---|---|---|
| Newegg | newegg.com | 113 | Best yield of any retailer. Strong on monitors. Watch third-party sellers. |
| ~~Slickdeals~~ | slickdeals.net | 101 | **Removed 2026-08-15** — static forum prices, all posts expired. See notes. |
| Back Market | backmarket.com | 93 | Refurb grading explicit. Confirm "unlocked" per listing. **Structural must-have conflict, confirmed 2026-11-02:** every Back Market phone/device listing says "Professionally refurbished by <independent reseller>" (e.g. "TheRightOne") — a third-party refurbisher network, not manufacturer/Apple/Samsung-certified. That fails hotspot-phone's, iphone-14-pro's, ups's, and playstation-5's "manufacturer/Sony/retailer-certified refurbished only, no third-party used" must-have outright, regardless of price or condition grade — discard those four items' Back Market results on sight, no page-open needed (playstation-5 confirmed 2026-11-04: backmarket.com/en-us/p/playstation-5 is "Proudly refurbished by Socalecomsales," a third party; see NOISE.md). airpods' must-have explicitly allows "third-party used, as long as the condition is stated," which Back Market does (Fair/Good/Excellent) — so Back Market DOES qualify there. Also found: Back Market mismatches CyberPower UPS model numbers to unrelated laptop power-adapter/inverter accessories (all "Laptops > Accessories & Components", all Out of Stock) — see NOISE.md; Back Market does not appear to carry actual UPS units at all. **Separately, Back Market's bare product-slug URLs (no UUID — e.g. `/p/playstation-5`, `/p/airpods-pro-3`, `/p/galaxy-a42-5g`) are category "starting at" pages, not one fixed listing: the displayed price depends on whichever condition/storage tab is default-selected at scrape time, so baseline.js can read a fake price "movement" between runs that's actually just a different default variant, not a real change.** URLs with a UUID path segment (e.g. `/p/samsung-galaxy-a16-5g-.../8973a87a-...`) are real per-condition listing pages and don't have this problem. |
| Adorama | adorama.com | 84 | B&H competitor, similar monitor stock. |
| Lenovo | lenovo.com | 55 | ThinkVision M-series, discounted hard and often. |
| B&H Photo | bhphotovideo.com | 53 | Payboo/instant-rebate prices differ from list. |
| Woot | woot.com | 51 | Amazon-owned closeouts. High variance, occasionally excellent. |
| Best Buy | bestbuy.com | 45 | Prices at `[data-testid="price-block-customer-price"]`. Open-box worth checking. |
| Mint Mobile | mintmobile.com | 43 | Cheap unlocked stock — verify no carrier lock before trusting. |
| ASUS | asus.com | 41 | ZenScreen line direct. |
| Micro Center | microcenter.com | 28 | Prices are per-store; needs a store set or results mislead. |
| Samsung | samsung.com | 28 | Verify eSIM by exact model number, US variant. |
| Monoprice | monoprice.com | 25 | Own-brand portable monitors, plain site, cheap. |
| Staples | staples.com | 15 | Thin catalog but reliably readable. |
| Target | target.com | 42 | Verified 2026-08-04 with scrape.js behavior — needs the scroll (probe.js's static look saw 0). Refurb-heavy results; watch condition. |
| Visible | visible.com | 46 | Verified 2026-08-04, `/shop/smartphones`. Carrier — **verify unlocked/no plan lock per listing** before trusting, same caveat as Mint Mobile. |
| Office Depot | officedepot.com | 34 | Verified 2026-08-04, search is `catalog/search.do?Ntt=`. Real titles (ViewSonic portable monitors seen). |
| Acer Store | store.acer.com | 21 | Verified 2026-08-04. Nitro PG1 portable line direct. Fixed page (baked search URL). |
| Arzopa | arzopa.com | 19 | Verified 2026-08-04, `/collections/portable-monitors`. Brand watchlist names directly; frequent discounts. |
| Motorola | motorola.com | 6 | Few prices on the listing page; product pages needed for real numbers. |
| UPERFECT | uperfect.com | 65 | Verified 2026-08-16 (local IP), `/collections/portable-monitors` — the `/collections/portable-monitor` guess in the old backlog 404s. Fixed page. Specialist brand, frequent discounts. |
| INNOCN | innocn.com | 20 | Verified 2026-08-16 (local IP), `/collections/refurbished-portable-monitor` — main portable collection holds only 2 products; the manufacturer-refurb one has the stock, and manufacturer-refurb is watchlist-allowed. Fixed page. |

**Added 2026-08-16, action needed:** uperfect.com and innocn.com must be added to the cloud environment's **Allowed domains** list before the next routine run, or both will die with `403 host_not_allowed`.

## Blocked — do not scrape directly

| Site | Domain | Result | Notes |
|---|---|---|---|
| Amazon | amazon.com | HTTP 503 | Blocked even from a residential IP. Reach via Slickdeals/Woot. |
| Camelcamelcamel | camelcamelcamel.com | HTTP 403 | Cloudflare challenge ("Just a moment..."). **Not usable** as an Amazon proxy. |
| eBay | ebay.com | HTTP 403 | Blocked on the search endpoint. |
| Dell | dell.com | HTTP 403 | "Access Denied" — aggressive filtering. |
| Walmart | walmart.com | extractor crash | Tested 2026-08-04: page DOM crashed the generic extractor mid-walk. Known hostile; parked. |
| Costco | costco.com | not tested | Membership pricing behind login. Low priority. |

## Thin or unresolved — need work before use

| Site | Domain | Result | What's needed |
|---|---|---|---|
| Google Store | store.google.com | 0 prices, HTTP 200 | Re-tested 2026-08-04 with scroll + 10s wait: still 0 — the generic extractor gets nothing from its markup. Parked. |
| PCPartPicker | pcpartpicker.com | 3 prices | Lazy table, but it's a *desktop* monitor category — its prices would pollute the portable-monitor cross-sectional median. Deliberately excluded. |
| DealNews | dealnews.com | 1 junk price | Real search endpoint found (2026-08-04): `dealnews.com/search.html?search=<q>` — but it returns pagination chrome, not deals. Parked. |
| Crutchfield | crutchfield.com | 40 prices, junk titles | 2026-08-04: `shopsearch/<q>.html` loads fine, but the star-rating link is the *only* qualifying link in the card ancestry (longest-link variant A/B'd: identical junk). Product title isn't reachable by the generic walk — needs a real per-site selector. |
| OnePlus | oneplus.com | HTTP 404 | `/us/store/phone` and `/us/store/smartphones` both 404. Correct store path still unknown. |
| Abt | abt.com | HTTP 404 | Two search-URL guesses 404'd (2026-08-02, 2026-08-04). Correct search path still unknown. |

## Untested backlog — ideas, in rough priority order

Candidates not yet probed, or excluded on watchlist grounds. Probe with
scrape.js behavior (scroll included) before promoting — probe.js's static
look undercounts (Target proved this).

| Site | Why it might help | Why it's still here |
|---|---|---|
| ViewSonic (viewsonic.com) | VX16 series on the watchlist | Mostly sells via retailers; direct store unverified |
| Sam's Club (samsclub.com) | Occasional sharp monitor/phone deals | Membership pricing may be gated like Costco |
| HP (hp.com) | Sells some portable displays | Catalog likely thin for this watchlist |
| Dell Outlet (dell.com/outlet) | Refurb monitors cheap | dell.com blocked the main probe; outlet subdomain untested |
| Gazelle / Swappa | Cheap used phones | **Excluded**: third-party used violates the watchlist must-have (new or manufacturer-refurb only) |
| Costco (costco.com) | Member prices are genuinely good | Pricing behind login; low priority |

## scrape.js behavior notes (2026-08-02, local test runs)

- **Office Depot — post-scrape verification block, 2026-11-30.** `scrape.js`
  itself succeeded (40 kept, no errors), but 11 straight Playwright
  verification attempts against a product page over the following ~10
  minutes all got HTTP 502 "upstream request failed" from officedepot.com
  itself (confirmed site-wide: the homepage and a second, unrelated product
  page failed identically). Looks like the site rate-limits/blocks a session
  after the scrape's own request volume, separate from its normal "reliably
  readable" behavior. If verification 502s right after a run's scrape, don't
  burn more than a few retries — treat it as blocked for the rest of that run
  and log the candidate to CANDIDATES.md unverified rather than stalling.
- **Back Market** — intermittent Cloudflare ("Just a moment"). Worked in the
  first probe, blocked in later runs. Expect flakiness; error lines are normal.
- **B&H, Micro Center** — occasionally Cloudflare-challenge one query then
  serve the rest. Repeated same-site requests in one run trigger it.
- **Adorama** — loads (HTTP 200) but the generic extractor gets nothing;
  likely shadow-DOM or iframe pricing. Parked.
- **Best Buy** — effectively dead, not merely thin. Across 2026-08-03..11 it
  produced 32 "0 prices extracted" errors, a dozen connection resets, and
  exactly ONE "listing": the price-range filter sidebar ("Unlocked Cell
  Phones", $100/$150/$200/$250/$500 — facet buckets, all above the $80 min, so
  the min-price filter never absorbed them as previously assumed). scrape.js
  now discards any card whose link points back at the search page itself,
  which removes the facet rows; the 0-prices problem is unfixed. Probe it
  again; if it errors, mark it Blocked rather than letting it fail weekly.
- **Slickdeals — REMOVED 2026-08-15.** It was 43% of all tracked listings and
  produced zero price movement in three weeks: a forum post's price is static
  text, so it can never clear the movement gate in README.md, and every thread
  the routine opened was expired. Restore only behind a live/expired filter.
- **Known noise**: "Save $50"-style badges get captured as prices. scrape.js
  now skips price nodes labelled save/off/was/reg/msrp/%, but verification on
  the product page is still the rule, not the exception.
- **Visible — broken `/buy/phones/` route, confirmed 2026-12-07.** The search
  page (`/shop/smartphones`) sometimes serves product-card links pointing at
  `/buy/phones/<slug>` instead of the usual `/shop/smartphones/<slug>`. That
  `/buy/phones/` path is a genuinely broken deployment, not a bot block: a
  real browser hitting it gets HTTP 200 but the page's own Next.js JS chunks
  404 (`/buy/_next/static/chunks/.../page-*.js`), so it never hydrates past
  "This page couldn't load" — confirmed on repeated direct loads, console
  errors and all. Two effects: (1) baseline.js keys listings by URL, so every
  phone card served with this link variant reads **NEW** this run even
  though it's the same long-standing FLAT listing under the old URL — six of
  this run's seven hotspot-phone "candidates" were this artifact, not real
  news, and were excluded from CANDIDATES.md on that basis; (2) at least one
  card's scraped price was flatly wrong for its product — Samsung Galaxy A37
  5G scraped at $115.00 via the broken link, but the real `/shop/smartphones/
  samsung-galaxy-a37-5g` page (confirmed on-page) charges $449.00, unchanged
  from every prior sighting. Corrected via `verify.js`. Re-probe before
  trusting a Visible "NEW" or outlier price again; if `/buy/phones/` still
  404s its own chunks, treat any price scraped through it as unverified.
- Yield varies run to run (anti-bot serving is nondeterministic). A site
  yielding 0 in one run and 25 in the next is normal; only a site erroring
  consistently across weeks needs attention.

---

## Rules

- A source returning zero results is logged as an **error**, never as "no
  deals found." Silent failure is the main way this routine rots.
- Record the seller for marketplace listings (Newegg/eBay/Walmart). A
  third-party seller at a suspiciously good price is usually not a deal.
- Amazon pricing is currently unreachable: Amazon and Camelcamelcamel are
  blocked and Slickdeals is removed. Treat Amazon as out of scope rather than
  inferring its prices from a third party.
- Shipping and tax are excluded from recorded prices unless the site makes
  them unavoidable — note it if so.
