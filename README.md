# Spinny Scraper — Used-Car Listings and Prices in Python

[![release](https://img.shields.io/github/v/release/2scraper/spinny-scraper?sort=semver)](https://github.com/2scraper/spinny-scraper/releases)
[![tests](https://github.com/2scraper/spinny-scraper/actions/workflows/tests.yml/badge.svg)](https://github.com/2scraper/spinny-scraper/actions/workflows/tests.yml)
[![canary](https://github.com/2scraper/spinny-scraper/actions/workflows/canary.yml/badge.svg)](https://github.com/2scraper/spinny-scraper/actions/workflows/canary.yml)
[![python](https://img.shields.io/badge/python-3.9%20%7C%203.12-blue)](https://www.python.org/)
[![licence](https://img.shields.io/badge/licence-MIT-green)](LICENSE)
[![engines](https://img.shields.io/badge/engines-playwright%20%7C%20selenium%20%7C%20puppeteer-lightgrey)](#which-engine)
[![runs without an account](https://img.shields.io/badge/runs%20without%20an%20account-yes-brightgreen)](#do-you-need-anything-paid)

**Spinny scraper** — an open-source (MIT) Python tool that reads spinny.com used-car listings and car detail pages and writes the displayed and all-in price, model, year, km driven, fuel type, owners and city to JSON or CSV. It needs no API key and no proxy: on 2026-12-27 a local Chromium on a datacentre server returned 22 cars from `/used-cars-in-delhi-ncr/s/` with `--pages 1`, every one of them priced; on 2026-09-11 a home connection got 62 with `--pages 3`. Use it for used-car price monitoring by city, or compare two runs with `diff_runs.py`.

Scrapes **Spinny** used-car listings and car detail pages into JSON or CSV,
through Playwright, Selenium, pyppeteer, or the 2Captcha Scraping Browser API
over CDP.

---

## Example output

One car from `sample_output.json`, read both ways: its card in the listing
(`--mode listing`) and its own page (`--mode detail`). The two rows join on
`sku`; the card has the strike price and the EMI, the page has the exact
odometer, the owners and the insurance:

```json
[
  {
    "source": "spinny.com",
    "scraped_at": "2026-09-11T13:32:24.556611+00:00",
    "url": "https://www.spinny.com/buy-used-cars/gurgaon/nissan/magnite/xv-premium-2021/31276728/",
    "sku": "31276728",
    "title": "2021 Nissan Magnite",
    "brand": "Nissan",
    "price": 545000.0,
    "currency": "INR",
    "original_price": 553000.0,
    "discount_pct": 1.45,
    "rating": null,
    "review_count": null,
    "in_stock": null,
    "image_url": "https://assets.spinny.com/sp-file-system/public/2026-09-11/7e6349fcc8c74c5694ef6a0c754f5c54/raw/file.JPG",
    "category": "cars",
    "price_source": "dom+attr",
    "page": 1,
    "position": 1,
    "model": "Magnite",
    "variant": "XV Premium",
    "year": 2021,
    "km_driven": 23500,
    "fuel_type": "Petrol",
    "transmission": "Manual",
    "rto": "HR98",
    "hub": "Sector 29, Gurgaon",
    "car_city": "gurgaon",
    "assurance": "assured",
    "price_all_in": 560000.0,
    "discount_amount": 8000.0,
    "emi_monthly": 9536,
    "tag": null,
    "km_driven_exact": null,
    "owners": null,
    "registration_year": null,
    "registration_month": null,
    "color": null,
    "seating_capacity": null,
    "insurance_validity": null,
    "insurance_type": null
  },
  {
    "source": "spinny.com",
    "scraped_at": "2026-09-11T13:33:47.986716+00:00",
    "url": "https://www.spinny.com/buy-used-cars/gurgaon/nissan/magnite/xv-premium-2021/31276728/",
    "sku": "31276728",
    "title": "2021 Nissan Magnite",
    "brand": "Nissan",
    "price": 545000.0,
    "currency": "INR",
    "original_price": null,
    "discount_pct": null,
    "rating": null,
    "review_count": null,
    "in_stock": true,
    "image_url": "https://assets.spinny.com/sp-file-system/public/2026-09-11/53977ed79ffe4ad0b72502d008c7673f/raw/file.JPG",
    "category": null,
    "price_source": "dom+jsonld",
    "page": null,
    "position": null,
    "model": "Magnite",
    "variant": "XV Premium",
    "year": 2021,
    "km_driven": null,
    "fuel_type": "Petrol",
    "transmission": "Manual",
    "rto": "HR98",
    "hub": "Sector 29, Gurgaon",
    "car_city": "gurgaon",
    "assurance": null,
    "price_all_in": 560000.0,
    "discount_amount": null,
    "emi_monthly": null,
    "tag": null,
    "km_driven_exact": 23675,
    "owners": 1,
    "registration_year": 2021,
    "registration_month": "February",
    "color": "brown",
    "seating_capacity": 5,
    "insurance_validity": "Sep 2027",
    "insurance_type": "Third Party"
  }
]
```

Full sample: [sample_output.json](sample_output.json) · 9 rows, 40 columns, collected 2026-09-11 (8 from `--mode listing`, 1 from `--mode detail`), no key and no proxy.

## Requirements and access

| | |
|---|---|
| Runtime | Python 3.9 or newer (the offline suite runs on 3.9 and 3.12 in CI); Playwright with its Chromium (primary); Selenium or pyppeteer as alternatives — one engine per virtualenv |
| Coverage | spinny.com listings by city and filter, and single car pages. India only, prices in INR. See [Coverage and limitations](#coverage-and-limitations) |
| Required for the documented scenario | **Nothing.** No key, no proxy, no account, no `.env` |
| Optional: a proxy | `--proxy` / `--proxy-file`: volume from many addresses, not access |
| Optional: 2Captcha Scraping Browser API | `--cdp-endpoint`: no local Chromium to install, and a chosen exit country (Playwright and pyppeteer; Selenium cannot authenticate one) |
| Optional: fingerprint | `--fingerprint`: a consistent device identity (Playwright and Selenium) |
| Captcha solving | Not needed: no challenge was rendered from any exit tested |
| Measured | Playwright on 2026-12-27 at commit `f5e3f51`, a Hetzner datacentre server, no credentials; all three engines on 2026-09-11; the weekly canary on a GitHub runner. See [Verification](#verification) |

## Quick start

```bash
git clone https://github.com/2scraper/spinny-scraper
cd spinny-scraper
python3 -m venv .venv
./.venv/bin/pip install -r requirements.txt -r requirements-playwright.txt
./.venv/bin/playwright install chromium

./.venv/bin/python playwright_scraper.py \
    --url "https://www.spinny.com/used-cars-in-delhi-ncr/s/" \
    --pages 1 --format both --out spinny_delhi
```

No key, no proxy, no account, no `.env`. `--pages` counts batches of about 20
cars reached by scrolling, so a larger number means more cars, not more URLs.

It writes three files to the current directory:

* `spinny_delhi.json` and `spinny_delhi.csv` — one row per car;
* `spinny_delhi.meta.json` — `status`, `stop_reason` and how many of the
  cars the site advertises this run holds.

If the run does not end with exit 0:

* **exit 3, blocked** — the site refused the page. None was seen in testing;
  try later or from another exit with `--proxy`.
* **exit 4, zero cars** — the page was served and lists nothing. The usual
  cause is a listing URL with no city in it.
* **exit 5 or 6, not obtained or partial** — 5: the content was never
  obtained (a timeout, a dead proxy); 6: rows were kept, but the grid
  stopped loading before the listing or the request was finished.

The full contract is under [Exit codes](#exit-codes). Setup, `.env` and exit
codes for the whole family:
[How to run the 2scraper scrapers](https://2captcha.com/h/how-to-run-2scraper-open-source-scrapers).

## Coverage and limitations

- **A run is a sample unless you scroll to the end.** The sidecar records the
  site's advertised total beside the rows collected. The site reorders the
  grid between loads, so two runs of one listing can hold different cars.
- **No page URLs**: `?page=N` is ignored by the site and `--concurrency`
  above 1 is refused. Split a large job by filter URL instead.
- **A listing URL needs a city**: one without it advertises a national total
  and shows no cars.
- **Listing cards round**: the exact odometer, owners, registration, colour
  and insurance come only from `--mode detail`, one car per run.
- **`price` leaves out registration transfer and insurance**; `price_all_in`
  includes them.
- **Discount columns are often empty**: how many cars carry a discount is the
  site's choice and has ranged from none to most of a listing.
- **`rating` and `review_count` are always null**: Spinny publishes none per
  car.
- **The Scraper API route returns no cars** on this site. Use a browser engine.

Details: [`--pages` scrolls](#read-this-first---pages-scrolls-it-does-not-fetch-pages),
[Traps that look like bugs](#traps-that-look-like-bugs) and
[Not supported](#not-supported).

## Examples

- [How to scrape Spinny](https://2captcha.com/h/how-to-scrape-spinny) — the step-by-step guide.
- [Spinny scraper on 2scraper.com](https://2scraper.com/scrapers/spinny-scraper/) — what it collects, requirements and related scrapers on one page.
- [How to run the 2scraper scrapers: setup, proxies, exit codes and access modes](https://2captcha.com/h/how-to-run-2scraper-open-source-scrapers) — installation, `.env`, `.meta.json` for the whole family.

Commands for filtered listings and single cars are under
[More commands](#more-commands).

## Verification

| Date, commit | Check | Conditions | Result |
|---|---|---|---|
| 2026-12-27, `f5e3f51` | Quick start install | a fresh virtualenv, Python 3.13, `requirements.txt` + `requirements-playwright.txt` (Playwright 1.66.1) | installs; every flag in the Quick start command is in `--help` |
| 2026-12-27, `f5e3f51` | Quick start, as written above | headless Playwright, no key, proxy, account or `.env`, one Hetzner datacentre server, twice | **22 cars, 22 priced**, `status: complete`, exit 0; the site advertised 1484; the same 40 columns in the same order as `sample_output.json`; no car carried a strike price that day |
| 2026-12-27, `f5e3f51` | `--mode detail`, one car from that run | the same | 1 row, exit 0, with exact odometer, owners, registration, colour and insurance |
| 2026-12-27, `f5e3f51` | Offline suite | `smoke_test.py` and `.github/ci_checks.py --all`, Playwright installed | passed |
| 2026-09-11 | All three engines, live | the same URL, no key, no proxy | 62 rows each, the same 62 car ids |
| 2026-10-19 to 2026-12-21 | [Canary](https://github.com/2scraper/spinny-scraper/actions/workflows/canary.yml), weekly | a GitHub runner, Delhi NCR, `--pages 3` | green on all 10 scheduled runs; the last: 74 cars, all priced, 1625 advertised, `complete` |

Selenium, pyppeteer and the paid routes were not re-run on 2026-12-27.

## Do you need anything paid?

**No.** Measured 2026-09-11: an ordinary local Chromium on a plain home
connection, with no API key and no proxy, returned **62 cars from
`/used-cars-in-delhi-ncr/s/` with `--pages 3`**, every one of them priced,
and exit 0. No refusal of any kind was observed on this site — from that
connection or from an Amsterdam datacentre exit. A Hetzner server was served
the same way on 2026-12-27.

That is unusual in this family of scrapers, and it is worth saying before the
credentials section rather than after it.

What the paid products buy here is [further down](#what-the-paid-products-buy-here);
the short version is volume from many addresses and no browser to install,
not access.

## Read this first: `--pages` SCROLLS, it does not fetch pages

**A Spinny listing has exactly one page, and `?page=N` is silently ignored.**
Measured 2026-09-11 through a real browser:

```
/used-cars-in-delhi-ncr/s/           first ids: 31483859, 31064888, ...
/used-cars-in-delhi-ncr/s/?page=2    first ids: 31483859, 31064888, ...
/used-cars-in-delhi-ncr/s/?page=3    first ids: 31483859, 31064888, ...
```

Identical. Not an error, not an empty result — page one, three times, under
HTTP 200. And the page publishes no pagination markup at all: zero
`link[rel=next]`, zero `page=` hrefs, no "Load more" and no numbered anchors
on a fully scrolled 15 MB capture.

So a listing is **one infinitely scrolling page** that hydrates 20 cars at a
time from an `api.spinny.com` XHR, and `--pages N` means *N batches of 20,
reached by scrolling*. `--pages 5` asks for 100 cars.

Two consequences:

* **`--concurrency` above 1 is refused**, in every engine, with that reason.
  Page 5 of an infinitely scrolling grid has no address to hand a worker. To
  parallelise, run several scrapes across Spinny's own filter URLs —
  `/used-maruti-suzuki-cars-in-delhi-ncr/s/`,
  `/used-cars-under-5-lakh-rs-in-delhi-ncr/s/` — which **are** separate
  addresses.
* **`pages_completed` in the sidecar counts batches of 20, not URLs**, and it
  can legitimately exceed `pages_requested`: one scroll round sometimes
  delivers two or three batches. So the row count of a `--pages N` run is
  not fixed: re-measured 2026-11-25, two Delhi runs a minute apart at
  `--pages 3` held 75 and 60 cars, and a manual test the same week saw 60 to
  100. The run stops after the round that reaches N × 20.

## What a healthy run looks like

All measured 2026-09-11, local Chromium, no key, no proxy (the row counts
of a `--pages` run vary between runs — see above; on 2026-11-25 Delhi
advertised 1705 cars):

| Run | Cars | Priced | All-in ≥ displayed | Site's own total | Status |
|---|---|---|---|---|---|
| `/used-cars-in-delhi-ncr/s/ --pages 3` | 62 | 62/62 (100%) | 62/62 (100%) | 1546 | complete |
| `/used-cars-in-bangalore/s/ --pages 2` | 62 | 62/62 (100%) | 62/62 (100%) | 822 | complete |
| `/used-luxury-cars-in-delhi-ncr/s/ --pages 4` | 40 | 40/40 (100%) | 40/40 (100%) | 40 | complete |
| `--mode detail` on one car | 1 | 1/1 | 1/1 | — | complete |

The luxury run is the useful one to look at: it took **40 of the 40 cars the
site advertises**, so the scroll ran to the end of a real listing rather than
to a threshold.

**Completeness is arithmetic here, not a guess.** Spinny prints its own total
beside the listing heading — "1546 Used cars in Delhi NCR" — so a run holding
62 of them is short by 1484, and the sidecar says so:

```json
"completeness": {"total_available": 1546, "rows_collected": 62,
                 "short_by": 1484, "scroll_settled": false,
                 "reached_target": true}
```

**That total moves between runs.** Two runs eleven minutes apart read 1546 and
1566 for the same listing. It is inventory, not a constant — do not pin a
test to it.

### All three engines agree

The same URL through all three, 2026-09-11: **62 rows each, the same 62 car
ids, and zero differing columns** on a car compared field by field across
them.

## Install

One engine, in its own virtualenv. The three engines' pins are mutually
unsatisfiable — playwright and pyppeteer disagree on `pyee`, pyppeteer and
selenium on `urllib3` — so installing all three into one environment lets pip
resolve the conflict by downgrading something you wanted.

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt -r requirements-playwright.txt
playwright install chromium        # not needed with --cdp-endpoint
```

Swap `requirements-playwright.txt` for `requirements-selenium.txt` or
`requirements-puppeteer.txt` for the other two. Python 3.9+.

## Credentials go in `.env`, never on the command line

A secret in `argv` is readable by anything that can run `ps`, and it lands in
your shell history.

```bash
cp .env.example .env      # then fill in what you use
python3 env_config.py     # prints what was picked up, without printing secrets
```

Precedence, highest first: **explicit flag → exported variable → `.env` →
default**. A `.env` never overrides something you typed.

`.env.example` documents exactly the four variables the code reads, and the
offline suite asserts the two sets are equal in both directions.

## More commands

```bash
# a city listing, five batches of 20 cars, JSON and CSV
python playwright_scraper.py \
    --url "https://www.spinny.com/used-cars-in-delhi-ncr/s/" \
    --pages 5 --format both

# a filtered listing — these ARE separate addresses, so several run in parallel
python playwright_scraper.py \
    --url "https://www.spinny.com/used-luxury-cars-in-delhi-ncr/s/"

# one car, with the exact odometer, the owner count, the colour and the insurance
python playwright_scraper.py --mode detail \
    --url "https://www.spinny.com/buy-used-cars/gurgaon/nissan/magnite/xv-premium-2021/31276728/"
```

### Every flag

| Flag | What it does |
|---|---|
| `--url` | The listing or car URL. Or `SPINNY_URL` in `.env`. |
| `--mode` | `listing` (default) or `detail`. |
| `--pages` | How many **batches of 20** to scroll to. Not URLs — see above. |
| `--category` | Label for the `category` column. Defaults to what the URL selects. |
| `--format` | `json`, `csv` or `both`. |
| `--out` | Output prefix (default `spinny_products`). |
| `--delay` | Seconds between pages. Nothing to pace here; kept for family parity. |
| `--retries` | Attempts per page load (default 3), pause doubling. |
| `--retry-delay` | Seconds before the first retry (default 2). |
| `--concurrency` | Accepted and **refused** with the reason. See above. |
| `--proxy` | One proxy URL. Credentials go through the driver, never argv. |
| `--proxy-file` | One proxy URL per line, to rotate across. |
| `--proxy-rotate` | `per-run` (default) or `per-page`. A Spinny run fetches ONE page, so `per-page` behaves like `per-run` (the run says so); the pool is still used to move off an exit that fails. |
| `--proxy-shuffle` | Shuffle the pool at startup. |
| `--proxy-block-retries` | Retries from OTHER exits when a page comes back unusable (default 2). |
| `--twocaptcha-key` | 2Captcha key. Prefer `.env`. |
| `--captcha-api` | `v2` (default) or the legacy `v1`. |
| `--solve-captcha` | `when-blocked` (default) or `always`. Buys nothing here — see below. |
| `--min-score` | Score to request for a score-based captcha: 0.3, 0.7 or 0.9, nothing else. No effect on Spinny, where no solve is bought. |
| `--cdp-endpoint` | Drive a remote browser over CDP instead of launching one. |
| `--allow-empty` | Write empty files when a FINISHED run found 0 rows (exit 4). Never after a block or a failed load (exit 3/5). |
| `--dump-html` | Save the exact HTML the parser saw — on success too — to exactly that path. |
| `--headless` / `--headful` | Default headless. |

Engine-specific, and the differences are asserted by the offline suite so
this table cannot go stale:

| Flag | playwright | selenium | pyppeteer |
|---|---|---|---|
| `--locale` | yes | — | — |
| `--fingerprint`, `--fp-tags`, `--fp-country` | yes | yes | — |
| `--chromium-path` | — | — | yes |

<a name="which-engine"></a>
### Which engine

**Playwright is the primary engine.** The other two are kept at parity and
must agree with it on exit codes, run status, and whether a run crashes or
spends money — the decisions all three share live in `page_flow.py` and
`output_writer.finish_run()`.

Known limits, stated here rather than left to be discovered:

* **Selenium cannot use an authenticated remote CDP endpoint.** Playwright's
  `connect_over_cdp` and pyppeteer's `browserWSEndpoint` take a full
  `ws://user:pass@host:port`; chromedriver's `debuggerAddress` takes a bare
  `host:port` with nowhere to put a password. A credentialed endpoint is
  refused with exit 2 rather than connected to and silently failing.
* **Selenium cannot authenticate a proxy at all.** Credentials are stripped
  and a warning says so. A proxy that then answers 407 is reported as a
  failed load (exit 5), not as the site blocking the run.
* **pyppeteer answers a proxy login over CDP `Fetch`**, because the
  `page.authenticate()` it ships calls a CDP method current Chromium no
  longer has. Verified 2026-11-25 against Chromium 154 through a local
  proxy that requires a login.
* **pyppeteer is effectively unmaintained**, and its own README points at
  Playwright. On Apple Silicon it downloads an x86_64 Chromium that will not
  open its DevTools socket — pass `--chromium-path` at a Chrome you already
  have. Verified working that way on 2026-09-11.
* **Chromium cannot authenticate a SOCKS5 proxy.** A `socks5://user:pass@…`
  entry is refused with exit 2 rather than being sent with the credentials
  silently dropped. Use an `http://` proxy entry.

### Modes

`--mode listing` reads the rendered grid. `--mode detail` reads one car out
of its own `["Product","Car"]` JSON-LD and its overview table, which adds
nine columns a card cannot carry: the **exact** odometer reading, the
previous-owner count, the registration year and month, the colour, the
seating capacity, the insurance validity and type, and the availability.

A detail row also carries the strike price, the rupee discount and the
monthly EMI when the car's own price box prints them; the "Similar cars"
strip below it belongs to other cars and is never read. `category` is null
in detail mode (a car page is not a listing to name), and `in_stock` is
null in listing mode (only a car page states availability).

`sku` is the same id in both modes, so a listing row and a detail row join
exactly — and they were checked against each other on a real pair. For car
`31276728`, both modes report `price` 545,000 and `price_all_in` 560,000; the
card says `km_driven` 23,500 and the detail page says `km_driven_exact`
23,675, which is the site's own rounding rather than a disagreement.

## Output

One row per car, same field order in JSON and CSV. `sample_output.json` and
`sample_output.csv` are cut from the runs above.

The first sixteen columns are the family's, byte-identical across every
scraper in this org: `source`, `scraped_at`, `url`, `sku`, `title`, `brand`,
`price`, `currency`, `original_price`, `discount_pct`, `rating`,
`review_count`, `in_stock`, `image_url`, `category`, `price_source`.

`page` is the batch of 20 a row falls in (the unit of `--pages`) and
`position` runs 1..N over the rows in the file, numbered after repeated
cars are dropped — the grid repeats some cars, and the sidecar's
`duplicates_dropped` says how many.

Then Spinny's own: `page`, `position`, `model`, `variant`, `year`,
`km_driven`, `fuel_type`, `transmission`, `rto`, `hub`, `car_city`,
`assurance`, `price_all_in`, `discount_amount`, `emi_monthly`, `tag`, and the
detail-only `km_driven_exact`, `owners`, `registration_year`,
`registration_month`, `color`, `seating_capacity`, `insurance_validity`,
`insurance_type`.

### Four prices per car, and they disagree

This is the thing to understand before using the numbers:

| Column | What it is |
|---|---|
| `price` | The **displayed** price. Excludes RC transfer and insurance. Quantised to two decimals of a lakh by the site itself ("3.88 Lakh"). |
| `price_all_in` | The site's own `data-price` attribute — the exact figure **including** those fees (392,000 for that same car). |
| `original_price` | The struck-through was-price, on the **displayed** basis. |
| `discount_amount` | Spinny's own exact rupee discount, off its badge. |

`price` and `original_price` are one basis; `price_all_in` is another. Mixing
them computes a negative discount that looks entirely plausible.
`discount_pct` is computed from the displayed pair and cross-checked against
`discount_amount`; it is `null` — never 0, never negative — when the two
figures are not what they were taken for. The all-in figure was the higher of
the two on **482 of 482** measured cards, and every run reports that share.

### Exit codes

`0` ok · `1` crash · `2` bad usage · `3` blocked · `4` zero cars ·
`5` the content was never obtained (a navigation timeout, a dead proxy, a
refused remote endpoint) · `6` partial.

A run that finds nothing **writes nothing**, so last night's good output is
never replaced by `[]`. Pass `--allow-empty` if an empty listing is the
answer you want recorded; it applies only to a run that finished (exit 4) —
a blocked run or one that never got its page (exit 3/5) leaves earlier
output alone either way. An empty CSV still carries its header.

Every run that saves rows writes `<out>.meta.json` beside the data: `status`, `stop_reason`,
`pages_requested`, `pages_completed`, the scroll trace, the listing's own
heading and the completeness arithmetic. A **failed** run writes no sidecar —
it would contradict the previous good data still sitting there.

`stop_reason` on a listing run is one of five, and the last two are `partial`:

| `stop_reason` | Means |
|---|---|
| `completed` | the batches `--pages` asked for were gathered |
| `no_new_products` | the grid stopped growing **and the site's own count agrees** the listing ran out — within one batch of 20, since a listing scrolled to its end can still come up a few cars short of its heading (414 of 421) |
| `no_results` | the site served the page with nothing on it — a filter nothing matches, a URL with no city, the `/used-cars` landing page (exit 4) |
| `scroll_stalled` | the grid stopped growing while the site still advertises more than a batch beyond it — the lazy load stalled, it did not finish |
| `scroll_budget_exhausted` | the round budget ran out with the grid still growing |

## Traps that look like bugs

**`hub` is null on ~2% of rows, and that is correct.** 10 of 705 measured
cards print no hub (2 of 62 on 2026-11-25). The hub is read from its own
slot on the card, so a hub without a comma ("Omaxe Mall Greater Noida") is
read too; everything else is read by pattern, so the other fields survive
the gap.

**`original_price` is null on ~8% of rows, and that is correct.** 20 of 705
cards carry no strike price — and those same 20 carry no discount badge, so
they are *not discounted* rather than *not parsed*. `discount_pct` is null on
exactly those rows.

> **The share of discounted cars is the site's choice and moves.** 685 of
> 705 on 2026-09-11; 0 of 186 on 2026-10-13; ~92% of a Delhi run on
> 2026-11-22 (an independent manual test), of which about a third showed
> "Ends today" instead of a rupee amount, so `discount_amount` is null on
> those; 0 of 62 on 2026-11-25. The coverage warnings for these two columns
> fire only when a card PRINTS a strike or a rupee badge that was not read.

**`rating` and `review_count` are null on every row of every run.** Spinny
publishes no car-level rating anywhere. The five inspection scores a detail
page shows are about different *parts* of one car, and the customer reviews
it publishes are about Spinny. The columns stay because consumers across this
family read them by name.

**The headline abbreviates the make.** 178 of 705 cards print "Maruti Swift"
for a maruti-suzuki and "Mercedes CLA" for a mercedes-benz. `brand` comes
from the URL's own make segment, so it reads "Maruti Suzuki" while `title`
still says what the card said.

**`km_driven` is the site's own rounding.** Cards print "63.5K km";
`--mode detail` gives you 63,417 in `km_driven_exact`.

**A listing URL with no city in it returns zero cars, confidently.** Spinny
scopes inventory by city, so a path that names none serves the grid container
and leaves it empty — while the heading above it advertises the national
total. Measured 2026-09-11: `/used-suv-cars/s/` says "2549 Used SUV cars in
India" and renders none of them; `/used-maruti-suzuki-cars/s/` says 1787 and
renders none. Exit 4, and the URL rather than a fault. Add a city:
`/used-suv-cars-in-delhi-ncr/s/`. `/used-cars` (no `/s/`) is an SEO landing
page with no grid at all — same answer.

**`delhi-ncr` is a region, not a city.** Its listing returns cars whose own
city segments are delhi, gurgaon, ghaziabad, noida, faridabad, sonipat and
karnal. That is why `car_city` comes from the car's URL rather than the
listing's.

**A detail page's `image_url` differs from its card's.** Spinny names a
different photograph of the same car in its structured data. It is the site
publishing two pictures, not the parser reading one badly.

## What the paid products buy here

All four are separately-billed [2Captcha](https://2captcha.com) products
behind one key.

**Captcha solving buys nothing on this site, and the reason is worth knowing.**
Spinny *has* a captcha configured on every page it serves — its markers
appear 31 times on a capture that had just delivered 482 cars — but it is
invisible, with a badge the site's own CSS hides. It scores a session in the
background rather than challenging it, so there is nothing rendered to solve.
No rendered challenge was observed from any exit tested. The solving path is
wired up and capped at one purchase per page, because a bot manager can be
switched on between deploys.

Because of that, the names of that captcha are deliberately **not** block
markers here: a marker that matches every page of the site it is meant to
guard is worse than no marker.

**One thing to watch over `--cdp-endpoint`:** the Scraping Browser's own
auto-solve extension noticed Spinny's invisible captcha and logged
`CAPTCHA detected` / `sent to 2captcha for solving` on a page that had
already delivered 62 cars (2026-09-11; no `solveFinished` followed within the
run). Nothing on this site needs solving, so if you are watching your bill,
that is where to look.

**The Scraping Browser API** (`--cdp-endpoint`) is a remote browser with a
persistent profile and a chosen exit country — no Chromium to install and no
infrastructure to patch. Verified 2026-09-11: 62 cars from
`/used-cars-in-delhi-ncr/s/`, identical to the local run. One live connection
per `pid`; a second concurrent run on the same profile gets a 500
(`profile_locked`, exit 5).

**Proxies** buy volume from many addresses. You are unlikely to need one for a
single run. A run fetches one page, so `--proxy-file` rotates only when an
exit fails (with `--proxy-block-retries`), and `--proxy-rotate per-page`
behaves like `per-run`; to spread volume, run several filter URLs. Each
rotation relaunches the browser, because replaying a bot manager's cookies
from a second address is a stronger signal than either address alone.

Verified 2026-09-11 through 2Captcha's residential gateway on an Indian exit
(Palghar, Maharashtra): 62 cars, 100% price coverage, identical to the direct
run. Two things are worth knowing before you use one here:

* **Chromium cannot authenticate a SOCKS5 proxy**, so a `socks5://user:pass@…`
  entry is refused with exit 2 rather than sent with its credentials silently
  dropped. If your gateway is SOCKS5, terminate the credentials in a local
  HTTP hop and point `--proxy` at that.
* **A rotating gateway can stall the lazy load.** Every request leaves from a
  different address, so the hydration XHR for the next batch sometimes never
  lands and the grid stops growing early — 22 cars on one run, 62 on the
  next against the same URL. The run reports that honestly as
  `scroll_stalled` (status `partial`, exit 6) rather than as a complete run
  holding a fraction, because the site's own advertised total says the
  listing had not run out. A sticky session avoids it.

**Fingerprints** (`--fingerprint`) buy a consistent device identity — the UA,
locale, timezone, screen and device pixel ratio all agreeing with one another
and with your exit country. Verified 2026-09-11: fingerprint 3088655 (IN)
applied to a live run.

**The Scraper API** (`scraper_api_client.py`) is a fourth, browserless
engine — and on this site it returns **no cars**, by construction: the first
response is a shell and the grid arrives by XHR after load. What comes back
varies: on 2026-09-11 a 1,873,849-byte shell ($0.0005); in a manual test on
2026-11-25, HTTP 200 with an empty body (exit 3) and, with
`--wait-state load`, HTTP 408 (exit 5). A shell with no cars exits **5**
(the listing was not obtained), not 4. Use a browser engine here. The client
ships because it is family core and is genuinely the right tool on sites
whose grid is server-rendered. It refuses a non-Spinny or non-https URL, a
car URL and a placeholder key before the paid call.

## Comparing two runs

```bash
python diff_runs.py --old monday.json --new tuesday.json --fail-on-change
```

Reports added, removed and changed cars by `sku`. It **refuses** to compare
two runs that are not both `complete`, or that were taken in different modes:
a partial run's un-fetched cars would otherwise read as sold.

**A `--pages` run is a sample, not the catalogue.** `complete` means "got
the batches asked for", and two such runs of one listing hold different cars
(Spinny reorders the grid between loads). So unless BOTH runs hold their
listing's advertised total (within one batch), cars in only one run are
listed as `only_in_old` / `only_in_new`, not removed/added, and
`--fail-on-change` ignores them. Price changes on cars both runs hold are
reported and counted either way. To diff membership, scroll to the end of the
listing (`--pages` above total ÷ 20), or narrow it with a filter URL.

Tracked: `price`, `original_price`, `discount_pct`, `currency`, `in_stock`,
`price_all_in`, `discount_amount` (`in_stock` is null on every listing row,
so it only ever changes between detail runs). Both price bases, on purpose — a car whose
displayed price is unchanged while its all-in figure rose has had a *fee*
changed, not a price cut.

A price difference that comes with a `price_source` difference is reported as
`source_changed`, not `changed`, and `--fail-on-change` ignores it: it says
something about our two snapshots, not about the site.

## Tests

```bash
python3 smoke_test.py     # 600+ offline checks, no network, no browser
pytest                    # the same suite, wrapped as one test
```

The suite passes with **no engine library installed at all** — each engine
group reports a skip instead, and CI's `engine-smoke` job installs all three
in separate virtualenvs and fails if any group skips, because "skipped,
engine absent" reads exactly like a passing run.

Fixtures are real captures, trimmed to whole cards and verified to parse
identically to the untrimmed original before being committed.

`canary.yml` runs one real listing weekly (Mondays) and asserts the row floor, the price
coverage, the two price bases, the uniqueness of `page`+`position`, the
site's own advertised total and the run status (the assertions are in
`.github/canary_check.py`; they test the parser and never a share of cars the
site chose to discount or show an EMI for). It is red on anything that did
not test the site: a block (exit 3), zero rows (exit 4) or content never
obtained (exit 5). Unlike every sibling repo's,
it needs **no credential** — dispatched for the first time on 2026-09-11 from
a bare GitHub runner it returned **82 cars, 82 priced, 79 with a hub,
advertised 1546, status `complete`**.

## Not supported

* **Sign-in, checkout, or anything behind an account.** This reads public
  listing and car pages.
* **`api.spinny.com`.** The site has a JSON API; this scraper drives a
  browser and reads the rendered grid. Pointing it at the API host is refused
  with that reason.
* **A `--country` flag.** Spinny is one storefront serving one country in one
  currency, so a country flag could only disagree with the URL. What varies is
  the **city**, and the city is part of the path.
* **Scraping at a volume Spinny has not agreed to.** Read the site's terms.
  This exists for price monitoring and market research at a human scale.

## FAQ

### Does Spinny have a public API?

This repository does not use one. The site's pages load their cars from a
JSON host of its own, `api.spinny.com`; this scraper drives a browser and
reads the rendered grid instead, and refuses a URL on that host. See
[Not supported](#not-supported).

### Is there a Spinny scraper API?

No hosted API: this is a command-line tool you run yourself, and one command
writes the rows to JSON or CSV with a `.meta.json` file beside them that
records whether the run completed. To run it on a schedule, put the
[Quick start](#quick-start) command in cron or a CI job.

### Do I need a key or a proxy?

No. The Quick start returned 22 priced cars from a Hetzner server with
neither on 2026-12-27. A proxy helps only to spread many runs across several
addresses.

### Is it legal to scrape spinny.com?

This is not legal advice. Scraping public pages is permitted in many
jurisdictions, but Spinny's terms of service, copyright in its photos and
texts, and data-protection law differ between countries. The tool reads
public listing and car pages and does not log in. Keep the request rate low
and respect the site's terms.

### Why does Spinny block headless browsers or datacenter IPs?

In testing it did not block either: headless Chromium was served from a
Hetzner server on 2026-12-27, and Chromium from a home connection and an
Amsterdam datacentre exit on 2026-09-11. An empty result is more often a listing URL with no
city in it (exit 4) than a block (exit 3).

### How do I run the Spinny scraper on a server?

Exactly as in the [Quick start](#quick-start): headless is the default, and
no display, key, proxy or `.env` is needed. On a bare Linux machine, install
Chromium's system libraries with `playwright install --with-deps chromium`.
Branch on the exit code and on `status` in the `.meta.json`.

### What fields does the scraper return?

40 columns, the same in both modes: `sku` (Spinny's car id), `title`,
`brand`, `model`, `variant`, `year`, `price`, `price_all_in`,
`original_price`, `km_driven`, `fuel_type`, `transmission`, `rto`, `hub`,
`car_city`, `emi_monthly` and more. `--mode detail` adds the exact odometer,
owners, registration, colour, seats and insurance. See [Output](#output).

### How often does it break when spinny.com changes?

A weekly canary reads the Delhi NCR listing from a GitHub runner and checks
prices, ids and the site's own total; it was green on all 10 scheduled runs
from 2026-10-19 to 2026-12-21. It does not cover car pages.

## Related scrapers

Same CLI conventions, same output contract (one row per item, JSON or CSV, a `.meta.json` sidecar and shared exit codes):

- [Vrbo scraper](https://github.com/2scraper/vrbo-scraper) — Vacation rental prices, ratings and property details…
- [Webmotors scraper](https://github.com/2scraper/webmotors-scraper) — Car and motorcycle listings from Brazil's webmotors.com.br…
- [Zimmo scraper](https://github.com/2scraper/zimmo-scraper) — Zimmo.be sale and rent listings
- [Autotrader scraper](https://github.com/2scraper/autotrader-scraper) — US car listings with VIN, fee-inclusive price, KBB fair…
- [Avito scraper](https://github.com/2scraper/avito-scraper) — Category and search listings, item pages and seller profiles…
- [Craigslist scraper](https://github.com/2scraper/craigslist-scraper) — Result lists and adverts from all 714 areas

All scrapers: [github.com/2scraper](https://github.com/2scraper) · Need another site? [Open a request](https://github.com/2scraper/.github/issues/new?title=%5BScraper%20request%5D%20)

## Licence and scope

MIT. Open source, no telemetry, no account required to run it.

Built by [2Captcha](https://2captcha.com). Integrates 2Captcha's captcha
solving, Scraping Browser API, proxies and fingerprints — and, as the
measurements above say plainly, needs none of them for a single run against
this site.
