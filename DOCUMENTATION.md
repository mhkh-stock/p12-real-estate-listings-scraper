# P12 — Real-Estate Listings Scraper + Price Analysis: Full Documentation

I am Muhammad Hashir. I built this project as a sample delivery for a service I offer buyers, small investors, and agents: I scrape a market's listings, load them into a database, and turn them into an area price analysis and an Excel dashboard that answer what homes are actually asking — by ZIP, by property type, and per square foot — and which ones have been sitting long enough to negotiate on.

This document explains the whole project in order. It covers the problem, the data, the pipeline, the database, the calculations, the checks, and the limits. Every number in this document comes from the code or the sample data in this repo. I checked each number before writing it.

One warning first. The listings in this sample are demo homes. I scraped them on 8 November 2026 from Scrapify Playground's Nestly home search in Austin, TX. That site is a practice site built to be scraped — it invites scraping on its own pages — so the scrape was welcome, and no real home, buyer, seller, or agent is involved. The dataset is SAMPLE data by nature. The scraper, the database load, the analysis, and the workbook are the real product here. The numbers only prove that the pipeline works.

## 1. Overview

This project is a re-runnable pipeline with four stages: scrape, store, analyse, present.

The **scraper** fetches one search page and then every listing's detail page, politely, with a 0.5-second delay and a named User-Agent. It writes a 28-column CSV and a JSON file with scrape metadata.

The **database** stage loads the CSV into SQLite under a star-lite schema: one fact table of listings and one area dimension, plus a summary view.

The **analysis** stage reads the database and writes a findings report in Markdown and two summary CSVs: sale listings by ZIP and by property type.

The **workbook** is the deliverable a buyer opens: an Excel file with a Dashboard of live-formula KPIs and a native chart, a Listings sheet where price per square foot and list-versus-estimate are formulas, and Area and Type Analysis sheets.

The sample snapshot holds 16 listings across 12 Austin ZIP codes. Twelve are for sale, 2 are pending under contract, and 2 are for rent. That status split drives the central design choice of the whole project: sale-price statistics cover active for-sale listings only. Pending listings are priced but under contract, so they are shown separately. Rentals are priced per month, so they are never mixed into sale-price statistics. Every stage — the database view, the analysis, the workbook formulas — enforces that separation.

A second design choice is proof of completeness. After scraping, the scraper cross-checks its count against the playground's own JSON feed. The scrape found 16 listings and the feed listed 16. Nothing was missed, and the metadata file records both counts so the claim can be checked later.

The tools are plain on purpose:

- Python with requests 2.31.0 and BeautifulSoup 4.15.0 for the scraper, pinned in `requirements.txt`.
- SQLite for the store. The schema is in `sql/schema.sql`.
- Excel, or Google Sheets, for the dashboard, built by openpyxl 3.1.2 with live formulas and one native chart.

There is no server and no paid service in this project.

## 2. Business problem

A buyer or small investor comparing listings by hand copies prices into a spreadsheet one by one. Next week they do it again. The copy is slow, the maths is thinner than the questions, and the sheet is stale before it is finished.

Headline price alone also misranks value. A large home and a small home at the same price are not the same deal. Price per square foot answers a different question than price. Days on market answers a third: which sellers have been waiting, and where an offer below asking has a chance. And a ZIP median built on one listing is not a market rate, however neatly it is formatted.

The business question behind this project is:

> "What are homes actually asking in this area — by ZIP, by type, per square foot — and which ones have been sitting long enough to negotiate on?"

That gave me five requirements for the build:

1. **The copying is automated.** One scraper run collects the search cards and the detail-page enrichment together, so the dataset is complete in one pass, not assembled by hand.
2. **Completeness is proven, not assumed.** The scrape count is cross-checked against the source's own feed, and the raw HTML snapshots are kept locally as provenance.
3. **Sale, pending, and rent never mix.** Monthly rent in a sale-price median would poison every number after it. The separation is enforced in the schema view, the analysis, and the workbook formulas.
4. **Thin counts are labelled thin.** A ZIP or type median on one listing is shown as a reference point, never dressed up as a market rate. The report says so on the page, not in a footnote.
5. **The dashboard re-runs itself.** Workbook KPIs are live formulas over the Listings sheet. Change a price and the medians, totals, and chart update. A typed-in total would go stale on the first edit.

## 3. What it delivers

The deliverables are the workbook, the findings report, the two summary CSVs, and the scraped dataset. All are in this repo, apart from the local database and HTML snapshots, which are rebuilt or re-scraped and not committed.

**The workbook.** `outputs/real_estate_price_analysis_SAMPLE.xlsx` is 14,745 bytes in the repo copy and carries SAMPLE labelling on the Dashboard. It has four sheets:

- **Dashboard.** Twelve KPIs as live formulas: total listings scraped 16, for sale 12, pending 2, for rent 2, total asking value $8,410,000, median asking price $550,500, mean asking price $700,833, cheapest $175,000 and priciest $2,150,000, median $323.50 per sqft, median 13 days on market, average list versus Nestly estimate −1.93%, and 6 for-sale listings with an HOA fee. Below the KPIs sits a by-property-type table with live formulas — count, mean price, median $/sqft, average days — and a native column chart of mean asking price by type.
- **Listings.** All 16 listings as an Excel Table across 20 columns. Price per sqft and list-versus-estimate are formula columns, not typed values.
- **Area Analysis.** Sale listings by ZIP, 10 ZIP rows, with a note that only ZIP 78704 has more than one listing.
- **Type Analysis.** Sale listings by property type, 5 type rows, with a note that single-listing types are shown for completeness.

**The findings report.** `outputs/price-analysis.md` states the headline KPIs, 3 findings with "so what" lines, the by-ZIP and by-type reads, the pending and rental listings kept out of the sale stats, data-quality notes, and re-run steps. Every name and number in it is computed from the database by the analysis script. A check enforces that no sample ZIP, type, or street name is hardcoded in the script.

**The summary CSVs.** `outputs/area_price_summary.csv` holds 10 ZIP rows with sale count, median and average price, median $/sqft, price range, and average days. `outputs/type_price_summary.csv` holds 5 type rows in the same shape.

**The dataset.** `data/raw/listings_SAMPLE.csv` holds the 16 listings across 28 columns. `data/raw/listings.json` holds the same rows plus scrape metadata: date, source, listing count, and the JSON-feed cross-check count.

**Checks.** `src/checks.py` runs 48 checks over the CSV, the JSON metadata, the SQLite database, the summary outputs, the workbook, the report generator, and even the check count stated in the docs. All 48 pass on the sample. Section 9 lists what they cover.

**Package note.** `PACKAGE-NOTE.md` describes how I sell this as a service, with three tiers. That file is about the offer, not the build, so I only mention it here and in the file list.

What this project does not deliver is just as clear. It does not value homes. It does not scrape sites that forbid scraping. It does not track price changes over time in this sample, though the package note describes that as a premium tier built on the same scraper. Section 12 covers these limits in full.

## 4. Data

The data file is `data/raw/listings_SAMPLE.csv`. It is in this repo. It holds 16 SAMPLE listings scraped on 8 November 2026 from Scrapify Playground's Nestly search for Austin, TX. The grain is one row per listing, keyed by `home_id`, `nl-1001` to `nl-1016`, all unique.

Twelve listings are `for_sale`, 2 are `pending`, and 2 are `for_rent`. The 12 for-sale listings span 10 ZIP codes; all 16 listings span 12 ZIP codes, 78701 to 78758, all Austin. Property types among the for-sale set: Single Family 7, Condo 2, Townhouse 1, Multi Family 1, Manufactured 1. The two rentals are an Apartment at $2,450 a month and a Single Family home at $3,200 a month. The two pending listings are priced at $875,000 and $535,000.

Each row joins two sources. The search card gives the listing's status, price, beds, baths, square feet, property type, address, city, ZIP, map coordinates, days on market, HOA fee, broker, agent, and detail URL. The detail page enriches it with description, feature tags, nearby schools with ratings, year built, lot size, parking, annual tax, the Nestly estimate, and a second HOA reading kept as an audit column. That join is the scraper's main value: the card alone does not carry year built, lot, tax, or estimate.

The CSV has 28 columns:

| Column | Meaning |
|---|---|
| `home_id` | Listing key, `nl-1001` to `nl-1016`. Unique. |
| `status` | `for_sale`, `pending`, or `for_rent`. |
| `price_usd` | Asking price. Monthly rent for `for_rent` rows. |
| `beds`, `baths` | Bedrooms and bathrooms. Baths can be a half. |
| `sqft` | Living area in square feet. Present for all 16. |
| `property_type` | Single Family, Condo, Townhouse, Apartment, Multi Family, or Manufactured. |
| `address`, `city`, `zip` | Full address, Austin, and ZIP code. |
| `lat`, `lng` | Map-pin coordinates from the search card. |
| `days_on_market` | Days on Nestly at scrape time, 2 to 55 across all 16. |
| `hoa_monthly_usd` | Monthly HOA fee. Zero means no HOA. |
| `broker`, `agent` | Listing brokerage and named agent. Demo names. |
| `description` | Detail-page overview sentence. |
| `features`, `schools` | Semicolon-separated tags and nearby schools with ratings. |
| `year_built` | Year built. Present for all 16, which proves every detail page was read. |
| `lot_sqft` | Lot size. Empty for condos, which have no lot. |
| `parking` | Parking description, for example "2 car garage". |
| `annual_tax_usd` | Annual property tax. Empty for rentals. |
| `zestimate_usd` | The Nestly estimate. Empty for rentals. |
| `hoa_detail_usd` | HOA fee read from the detail page. Audit column. |
| `detail_url` | Full detail-page URL. |
| `scrape_date`, `source` | 2026-11-08 and the Nestly search path. |

Three data facts need stating plainly.

First, empty means not published, never zero. Rentals carry no annual tax and no estimate, and the cells are empty. Condos carry no lot size. HOA is the opposite convention: zero means no HOA, because the site prints "HOA None". Nine of the 16 listings have HOA zero; 7 carry a monthly fee, 6 of them among the for-sale set, with a median fee of $165 a month.

Second, one lot size is an outlier and it is kept exactly as scraped. Listing `nl-1015` reports a 4,278,744-sqft lot, against a median lot of 7,622 sqft across sale and pending listings. It is flagged in the report and the data dictionary, never silently edited, and the analysis reports median lot rather than mean lot so the outlier cannot bend the headline.

Third, the HOA fee is read twice, once from the search card and once from the detail page, and the two readings agree wherever both are present. That agreement is a check, not a hope. It proves the card parser and the detail parser read the same listing the same way.

The data dictionary lives in `data/README.md`, including the known quirks, and this section repeats it so the document stands alone.

For a real client, the same scraper points at their market's listings in the same card-and-detail shape, on a site they have the right to scrape. Section 10 and section 12 explain honestly what has to change for that reuse, starting with the scrape date, which is currently fixed in the script.

## 5. Architecture / pipeline

The pipeline has five small scripts. Each one does one job, and they run in order.

```text
scrapifydatalabs.com/playground/nestly/
        │  search page + 16 detail pages, 0.5 s delay
        ▼
src/scrape_nestly.py ──▶ data/raw/listings_SAMPLE.csv
                         data/raw/listings.json
                         data/raw/html/*.html (local only)
                                  │
                                  ▼
src/build_sqlite.py ──▶ data/processed/listings.db (local only)
                                  │
                                  ▼
src/analyze.py ──▶ outputs/price-analysis.md
                   outputs/area_price_summary.csv
                   outputs/type_price_summary.csv
                                  │
                                  ▼
src/build_workbook.py ──▶ outputs/real_estate_price_
                          analysis_SAMPLE.xlsx
                                  │
                                  ▼
src/checks.py ──▶ 48 pass/fail checks over every stage
```

**Stage 1: scrape.** `src/scrape_nestly.py` fetches the search page, parses the 16 listing cards, then fetches each detail page with a 0.5-second delay between requests and a named User-Agent that says who is scraping and why. It saves the raw HTML of the search page and all 16 detail pages locally as provenance. Then it cross-checks the count against the playground's JSON feed and writes the CSV and JSON. The feed check is a bonus, never fatal: if the feed cannot be read, the scrape still completes and the metadata records that the count is unavailable.

**Stage 2: store.** `src/build_sqlite.py` deletes any old database, creates the schema from `sql/schema.sql`, loads the area dimension and the fact table, and computes price per sqft for for-sale listings at load time. It prints the loaded count.

**Stage 3: analyse.** `src/analyze.py` reads the database, splits listings by status, computes the headline statistics, the by-ZIP and by-type summaries, the estimate gaps, and the lot outlier watch, then writes the report and the two summary CSVs. Every name in the report — the cheapest and priciest per sqft, the longest-sitting home, the multi-listing ZIP, the dominant type — is computed from the data, never typed in. A check guards that, because a hardcoded ZIP once crashed this script on a variant dataset.

**Stage 4: present.** `src/build_workbook.py` reads the raw CSV and the two summary CSVs and builds the four-sheet workbook. The Listings and Dashboard sheets are live formulas. The Area and Type Analysis sheets carry the analysis values, with their thin-count notes. Stage order matters: the workbook builder needs the summary CSVs, so the analysis runs before it.

**Stage 5: check.** `src/checks.py` recomputes the headline numbers from the CSV, reconciles the database against the CSV, asserts the workbook structure and formulas, and asserts the report generator hardcodes no sample names. It exits with a failure code if any check fails. Section 9 gives the details.

One design point runs through the pipeline. Each stage reads the previous stage's file, never a shared memory state, so any stage can be re-run on its own and the proof trail is the files themselves. The cost is order dependence, stated plainly in section 10: on a fresh clone the database must be built before the analysis and the checks, because the database file is not committed.

## 6. Database design

The store is a star-lite schema in SQLite: one fact table, one dimension table, and one view. The DDL is in `sql/schema.sql`. The database file, `data/processed/listings.db`, is a local build artefact. It is gitignored, it is not in the repo, and `src/build_sqlite.py` rebuilds it from the CSV in one run.

**`fact_listings`** — one row per listing, 16 rows. The primary key is `home_id`. Columns carry status, price, computed price per sqft, beds, baths, sqft, property type, address, city, ZIP, coordinates, days on market, HOA fee, broker, agent, description, features, schools, year built, lot size, parking, annual tax, Nestly estimate, scrape date, and source. The ZIP column references the area dimension. Constraints guard the basics: status must be one of the three known values, price must be positive, sqft must be positive when present, and days on market cannot be negative. Three indexes cover ZIP, property type, and status, the three columns every summary groups or filters by.

**`dim_area`** — one row per ZIP code, 12 rows. Columns are ZIP as primary key, city, and a listings count. The count covers all statuses, so it answers "how many listings did we scrape in this ZIP", while the sale-only summaries answer the pricing question. The two must not be confused, and the view below keeps them apart.

**`vw_area_price_summary`** — a view over for-sale listings only, grouped by ZIP: sale count, average price, average price per sqft, minimum and maximum price, and average days on market. It has 10 rows, one per ZIP with an active sale listing. The view is the schema-level enforcement of the status rule: rent, priced per month, can never enter an area price average through this view. Note that the view averages where the analysis report medians. With counts this thin the report leads with medians, and the view is the quick SQL read.

Two design facts need stating plainly.

First, price per sqft is stored on the fact table, computed at load time, and only for for-sale listings. Pending and rental rows carry it as NULL. That mirrors the workbook, where the $/sqft formula column returns blank for non-sale rows. The stored value is rounded to cents at load, which is why the database median $/sqft reads $323.50 while the workbook's live division gives $323.5015 before formatting. Same listings, two rounding points, both stated.

Second, two CSV columns do not reach the fact table: `hoa_detail_usd`, the audit reading, and `detail_url`. The audit column has done its job once the checks confirm card and detail agree, and the URL lives in the CSV and the workbook. Features and schools are stored as semicolon-separated text, exactly as scraped. Splitting them into child tables would be the next step for feature-level analysis; at 16 listings it would add joins without adding answers.

## 7. Transformation & analysis logic

This section lists every calculation, so the logic can be checked against the CSV.

### The status rule

Every sale-price statistic covers the 12 active `for_sale` listings only. Pending listings join exactly one calculation, the list-versus-estimate gap, because they are priced and carry estimates. Rentals join no price statistic at all. Their $2,450 and $3,200 monthly rents are reported as rents, in their own line, never averaged with asking prices.

### Headline statistics

Total asking value is the sum of for-sale prices: $8,410,000. Median asking price is $550,500, the middle of the 12 prices. Mean asking price is $700,833. The mean sits well above the median because one listing, 18 Westlake Dr at $2,150,000, pulls it up. That gap is why the report leads with the median. Cheapest for-sale listing is $175,000; priciest is $2,150,000.

Price per sqft is price divided by living area, per listing. Median is $323.50 and mean is $331.28 across the 12 for-sale listings. The cheapest per sqft is Lot 42 Pioneer Trails, a Manufactured home at $175,000 and $144.63 per sqft. The priciest per sqft is 18 Westlake Dr, Single Family at $2,150,000 and $446.06 per sqft. The same home is priciest on both measures; the cheapest home is also cheapest per sqft, by a wide margin. A per-sqft sort and a price sort still answer different questions in the middle of the table, which is the report's second finding.

Days on market across for-sale listings: median 13 days, mean 18.6 days. The longest-sitting listing is 18 Westlake Dr at 55 days. The second longest is the $895,000 six-bedroom Multi Family home on E Cesar Chavez St at 40 days. Those are the #1 and #3 asking prices in the set. The newest listing, 128 Mueller Blvd, sits at 4 days. Expensive homes wait; that is the report's third finding, and time on market is the negotiation signal.

### List versus estimate

For each priced listing, sale and pending, the gap is (price − estimate) / estimate. All 14 priced listings sit below their Nestly estimate. The average gap is −1.93%, with a range of −3.23% to −1.37%. The estimates read like a ceiling on this snapshot, not a target. That is a finding about these demo listings, not a pricing rule, and the report says so. In the workbook, the list-versus-estimate formula column computes the same gap per listing, blank for rentals, and the Dashboard averages that column. So the Dashboard's −1.93% covers sale plus pending, while its other price KPIs cover for-sale only. The label does not say that, and section 12 notes it.

### By ZIP and by type

By-ZIP summaries group for-sale listings by ZIP and report count, median and average price, median $/sqft, price range, and average days. Only ZIP 78704 has more than one active sale listing: n=3, median $589,000, prices from $299,000 to $1,149,000, average 13.7 days. Every other ZIP row is a single listing. The area table is therefore a per-listing reference, not a set of market rates, and both the report and the workbook sheet say so at the top.

By-type summaries group the same way. Single Family dominates with 7 of 12 sales, median $625,000 and median $327.36 per sqft, average 21.4 days. Condo has 2 listings, median $359,000 and the highest median $/sqft at $410.45. Manufactured, Multi Family, and Townhouse are single listings each, shown for completeness, not as type rates. The Dashboard's by-type table recomputes count, mean price, median $/sqft, and average days as live formulas, so it stays true if a price on the Listings sheet changes. The Type Analysis sheet carries the analysis script's values, including median price, which the Dashboard table does not show.

### Workbook formula logic

Medians under a status condition need care in Excel. The Dashboard uses the `AGGREGATE` percentile form over a range divided by its condition, which ignores the errors the division creates for non-matching rows. The formulas are written in the `_xlfn.` OOXML form, because plain `AGGREGATE` and `MINIFS` do not calculate in LibreOffice while Excel reads the prefixed form identically. I verified the recalculated values in LibreOffice for this document: 16 listings, $8,410,000 total asking, $550,500 median price, $323.50 median $/sqft, 13 median days, −1.93% average gap. Cheapest and priciest use `MINIFS` and `MAXIFS` under the for-sale condition. Totals use `SUMIF`, means use `AVERAGEIF` and `AVERAGEIFS`, counts use `COUNTIF` and `COUNTIFS`.

### What I deliberately did not do

I did not add a valuation model, a price prediction, or a map. Sixteen demo listings cannot support a valuation, and a map of demo pins would be decoration. I also did not clean the lot outlier or fill the rental nulls. Kept as scraped and flagged beats silently edited, every time.

## 8. Outputs

The project produces these outputs. All are in this repo except the local database and HTML snapshots, which are marked as such.

**`outputs/real_estate_price_analysis_SAMPLE.xlsx`** — the deliverable. Four sheets: Listings, Dashboard, Area Analysis, Type Analysis, opening on the Dashboard. It carries the SAMPLE note, 12 KPI formulas, the live by-type table, one native chart, and formula columns for $/sqft and list-versus-estimate. In the repo copy it is 14,745 bytes. I rebuilt it from a clean copy and recalculated it in LibreOffice to confirm the KPI values.

**`outputs/price-analysis.md`** — the findings report. Headline KPIs, 3 findings, by-ZIP and by-type reads, pending and rentals, data-quality notes, and re-run steps. Every name and number computed from the database.

**`outputs/area_price_summary.csv`** — 10 ZIP rows: sale count, median and average price, median $/sqft, minimum and maximum price, average days on market.

**`outputs/type_price_summary.csv`** — 5 property-type rows in the same shape.

**`data/raw/listings_SAMPLE.csv`** and **`data/raw/listings.json`** — the scraped dataset and its metadata. They are inputs to the later stages, but I list them here because they are also the proof trail: every number in the report and workbook traces back to these files, and the JSON records the 16-equals-16 feed cross-check.

**`data/processed/listings.db`** — the SQLite star-lite database. Local only, gitignored, rebuilt by `src/build_sqlite.py`. The analysis and the checks need it present.

**`data/raw/html/`** — raw HTML snapshots of the search page and all 16 detail pages. Local only, gitignored, kept as scrape provenance. A fresh clone re-scrapes to recreate them.

There is no PDF in this project. The workbook is the deliverable and the Markdown report is its written companion.

One output fact needs stating plainly. The workbook carries formulas without cached values, because openpyxl writes formulas and does not calculate them. Opened in Excel, Google Sheets, or LibreOffice, every KPI calculates and shows. Read by a tool that does not calculate formulas, the KPI cells show as blanks. The checks script works around this honestly: it recomputes the numbers from the CSV and asserts the formula structure, instead of pretending to read calculated values. The Area and Type Analysis sheets are the exception inside the workbook: they carry values computed by the analysis script, so editing a price on the Listings sheet updates the Dashboard but not those two sheets until the pipeline re-runs.

## 9. Data-quality checks

`src/checks.py` holds 48 checks. I ran it on the sample and all 48 pass. Every check recomputes from the CSV, the JSON, or the database independently. Nothing trusts a number typed in the README. If the data changes, the checks fail loudly instead of silently disagreeing with the report or the workbook.

The checks fall into eight groups.

**Scrape completeness (5 checks):** 16 listings scraped; the CSV has exactly the 28 expected columns in order; the scrape count matches the playground JSON feed count, 16 equals 16; `home_id` values are unique; the ids are exactly `nl-1001` to `nl-1016`.

**Status split (3 checks):** 12 for sale, 2 pending, 2 for rent.

**Field sanity (14 checks):** every price positive; every sqft positive; beds 1 to 6; baths 1 to 5.5; all ZIPs Austin 787xx; 12 distinct ZIPs; latitude and longitude inside Austin ranges; days on market 0 to 60; every listing has an address and an https detail URL; year built present for all 16, proving every detail page was enriched; rentals have no tax and no estimate; rent prices are $2,450 and $3,200 a month; condos have no lot size.

**HOA cross-check (2 checks):** the HOA fee agrees between the search card and the detail page wherever both are present; HOA zero, meaning no HOA, on exactly 9 listings.

**Headline numbers recomputed from the CSV (7 checks):** sale total asking value $8,410,000; sale median price $550,500; sale median $323.50 per sqft; sale median 13 days on market; all 14 priced listings below their Nestly estimate; the average gap is negative, about −1.9%; the lot outlier `nl-1015` is kept as scraped at 4,278,744 sqft.

**SQLite load (4 checks):** the database holds 16 listings; the database sale total reconciles to the CSV at $8,410,000; the area view has 10 ZIP rows, sale only; the database median $/sqft reconciles to $323.50.

**Analysis outputs (4 checks):** the area summary has 10 ZIP rows; ZIP 78704 is the only multi-listing ZIP at n=3; the type summary has 5 types; Single Family dominates at 7 of 12 sales.

**Workbook, report generator, and docs (9 checks):** the workbook file exists; it has the 4 expected sheets in order; the Listings sheet holds 16 rows; the $/sqft and list-versus-estimate columns are formulas, not typed values; the Dashboard carries at least 10 live KPI formulas; the Dashboard has a native chart; `src/analyze.py` hardcodes no sample names, ZIPs, or counts; the README and package note state the real check count, 48. That last check exists because the stated count drifted once, and now the docs cannot drift silently again.

Beyond the script, I verified a few things by hand for this document. The by-type counts sum to the 12 for-sale listings. The ZIP 78704 median matches its three prices. I rebuilt the project from a clean copy without the database — build the database, analyse, build the workbook, check — and all 48 checks passed there too. I recalculated the rebuilt workbook in LibreOffice and read the Dashboard back: 16 listings, 12 for sale, 2 pending, 2 for rent, $8,410,000 total asking, $550,500 median price, $700,833 mean, $175,000 to $2,150,000 range, $323.50 median $/sqft, 13 median days, −1.93% average gap, 6 HOA listings, and the by-type table matching the summary CSV.

What the checks do not cover, I should state. They pin the SAMPLE's expected values and this snapshot's exact shape — 16 listings, these ids, these ZIPs. On a re-scrape or a client's market they will fail by design until the expected values are updated. They need the database built first, so on a fresh clone the load stage runs before the checks. They assert workbook formula structure, not calculated values; the LibreOffice recalculation above is the value proof, done by hand for this document. And I did not re-run the live scrape for this document, because the scraper's pinned libraries were not installed in the checking environment; the committed CSV, JSON metadata, and local HTML snapshots are the scrape evidence, and the re-scrape step is stated honestly in section 10.

## 10. How to run / reproduce

From a fresh clone of this repo, five steps reproduce the sample from the committed data. A live re-scrape is the optional first move, stated separately because it needs the network and the pinned libraries.

1. Clone the repo and move into its folder: `git clone https://github.com/mhkh-stock/p12-real-estate-listings-scraper` then `cd p12-real-estate-listings-scraper`. Install the pinned dependencies: `pip install -r requirements.txt` (requests 2.31.0, BeautifulSoup 4.15.0, openpyxl 3.1.2, verified with Python 3.12).
2. Build the database: `python3 src/build_sqlite.py`. This step is required on a fresh clone, because `data/processed/listings.db` is not committed and the analysis and checks read it. Expect "loaded 16 listings".
3. Run the analysis: `python3 src/analyze.py`. It regenerates the findings report and both summary CSVs, and prints the median price, median $/sqft, and average estimate gap.
4. Build the workbook: `python3 src/build_workbook.py`. It needs the summary CSVs from step 3, so the order matters.
5. Run the checks and open the deliverable: `python3 src/checks.py` — expect "48 passed, 0 failed" — then open `outputs/real_estate_price_analysis_SAMPLE.xlsx` in Excel, Google Sheets, or LibreOffice. The Dashboard calculates on open: 16 listings, $8,410,000 total asking value, $550,500 median price.

Optional live path, outside those five steps: `python3 src/scrape_nestly.py` re-scrapes the search page and all 16 detail pages from the playground, with the 0.5-second polite delay, and rewrites the CSV, JSON, and local HTML snapshots. Two honest warnings. The scrape date in the script is fixed at 2026-11-08, so a re-scrape today would label fresh rows with the original date until that constant is updated. And a re-scrape overwrites the committed sample files, so run it in a copy if the original snapshot must be kept.

For a real client, the reuse path is this. Confirm in writing that the source site allows scraping, or scrape the client's own listings. Point the scraper at their market search in the same card-and-detail shape, update the scrape date, and re-run stages 2 to 5. Pagination is the obvious next step for a multi-page market; this search page holds all 16 listings on one page, so the sample scraper reads one page. Update the expected values in `src/checks.py` to the new market before trusting its verdict. Until then, the checks will fail on new data by design; that failure is the reminder to update them, not a sign the pipeline is wrong.

## 11. Results

These results describe the SAMPLE snapshot: 16 demo listings in Austin, scraped 8 November 2026. They show what the pipeline surfaces. They are not claims about the real Austin market.

**Every listing is priced below its Nestly estimate.** Fourteen of 14 priced listings, sale and pending, sit below the site's own estimate, by −1.93% on average, range −3.23% to −1.37%. On this snapshot the estimates read like a ceiling, not a target. A buyer opening below asking has the estimate on their side, and a seller pricing at the estimate is pricing above every comparable in the set. The estimate is the playground's demo figure, so the gap is a finding about this snapshot, not a pricing rule for any real market.

**Price per sqft is the real spread, not price.** The cheapest home per sqft is Lot 42 Pioneer Trails at $144.63 per sqft, a Manufactured home asking $175,000. The priciest is 18 Westlake Dr at $446.06 per sqft, Single Family asking $2,150,000. That is a threefold spread per square foot. Headline price alone misranks value in the middle of the table: the Condo median of $410.45 per sqft is the highest type median, above Single Family's $327.36, even though the Condo median price of $359,000 is far below the Single Family median of $625,000. Small downtown units cost more per foot. A per-sqft sort answers a different question than a price sort, and a buyer needs both.

**Days on market splits the set in two.** Median is 13 days, but the $2,150,000 Westlake home has sat 55 days and the $895,000 six-bedroom has sat 40 days. Those are the #1 and #3 asking prices. The newest listing sits at 4 days. Time on market is a negotiation signal a buyer can read straight off the sheet: expensive homes wait, and waiting sellers negotiate.

**The area story is honestly thin.** Only ZIP 78704 has more than one active sale listing, n=3 with a median of $589,000. Every other ZIP is a single listing, so no ZIP median here is a market rate. The pipeline reports the table as a reference and leads with the type table instead. On a real market scrape with hundreds of listings, the same code produces ZIP medians worth quoting. The method scales; the sample count is the limit, and the report says so on the page.

**The pipeline held up.** All 48 checks pass. The scrape count matches the source's own feed, 16 equals 16. The HOA readings agree between card and detail. The database reconciles to the CSV. A clean rebuild reproduces the analysis and the workbook, and a LibreOffice recalculation matches the recomputed KPIs. Every figure traces to the scraped CSV.

If this were a real client's market, my reading would be: sort by $/sqft within type, open negotiations on the longest-sitting listings first, and re-scrape weekly so price changes and new listings show up as a diff instead of a fresh manual copy. The next question would be sold prices against asking prices, which listing data alone cannot answer. I would not pretend it can.

## 12. Limitations & honest notes

I keep this section blunt. A client should know the edges before paying, not after.

- **Demo listings, one city, one day.** Sixteen Austin demo homes scraped 8 November 2026 from a practice site built to be scraped. No real home, buyer, seller, or agent is involved. A real market has hundreds of listings across many ZIPs and moves daily.
- **ZIP and type medians are thin.** Only ZIP 78704 has more than one active sale listing, n=3. Three of the five property types are single listings. Those rows are reference points, not market rates, and the report and workbook say so at the top of the tables.
- **Estimates are the site's, not a valuation.** The Nestly estimate is the playground's demo figure. The −1.93% gap is a finding about this snapshot. Nothing here values a home.
- **One search page, no pagination.** The scraper reads one search page because this search holds all 16 listings on it. A multi-page market needs pagination support added before the scrape is complete, and the feed cross-check is what would catch a short scrape.
- **The scrape date is fixed in the script.** `SCRAPE_DATE` is 2026-11-08. A re-scrape overwrites the CSV, JSON, and HTML snapshots and labels the fresh rows with the original date until the constant is updated. Snapshot history is not kept; each run replaces the last.
- **Stage order matters.** The database is not committed, so a fresh clone builds it before the analysis and checks. The workbook builder needs the summary CSVs, so the analysis runs before it. The analysis also reads the JSON feed count; if a scrape could not read the feed, that count is empty and the report step needs attention before it can state completeness.
- **Two workbook sheets carry values, not formulas.** Area Analysis and Type Analysis hold the analysis script's computed values. Editing a price on the Listings sheet updates the Dashboard live, but those two sheets stay stale until the pipeline re-runs. Their notes also name ZIP 78704 directly, which a different market would need updated.
- **The estimate-gap KPI covers sale plus pending.** The Dashboard averages the list-versus-estimate column, which holds gaps for sale and pending listings. Its other price KPIs cover for-sale only. The label does not state the wider base.
- **Formulas need a calculating app.** The workbook carries live formulas without cached values. Excel, Google Sheets, and LibreOffice calculate them on open. A raw file reader that does not calculate formulas shows blanks instead of KPI values. The median formulas use the `_xlfn.` OOXML form so they calculate in both Excel and LibreOffice.
- **Kept as scraped, flagged, never edited.** The 4,278,744-sqft lot outlier, the rental nulls, and the condo lot nulls stay exactly as the site published them. Median lot is reported instead of mean lot so the outlier cannot bend the headline.
- **Checks pin the sample.** The expected values in `src/checks.py` are this snapshot's numbers, ids, and ZIPs. They must be updated before the checks mean anything on a re-scrape or a client's market. They assert workbook formula structure, not calculated values.
- **Scraping permission is the client's to confirm.** This sample scrapes a site that invites it, politely, with a named User-Agent and a 0.5-second delay. A real order scrapes only sites that allow it or the buyer's own listings, confirmed in writing before the first fetch. Never a portal that forbids scraping.

None of these limits break the core promise. The buyer gets a re-runnable pipeline: listings scraped completely, stored cleanly, analysed honestly with thin counts labelled thin, and presented in a dashboard that re-runs itself. The limits mark where this project ends and a bigger engagement would begin.

## 13. File structure

Every file below is in this repo on GitHub, apart from the database and the HTML snapshots, which are local build and scrape artefacts and are marked as such. I checked the repo contents directly before writing this list.

```text
p12-real-estate-listings-scraper/
├── README.md                    Project summary, findings,
│                                and verified numbers
├── DOCUMENTATION.md             This document
├── PACKAGE-NOTE.md              Service tiers and what is not included
├── LICENSE                      Licence file
├── requirements.txt             requests, BeautifulSoup,
│                                openpyxl, pinned
├── .gitignore                   Local artefacts excluded:
│                                database, HTML snapshots
├── data/
│   ├── README.md                Data dictionary and known quirks
│   ├── raw/
│   │   ├── listings_SAMPLE.csv  16 SAMPLE listings, 28 columns
│   │   ├── listings.json        Same rows + scrape metadata
│   │   │                        and feed cross-check
│   │   └── html/                Raw HTML snapshots, search +
│   │                            16 detail pages (local only,
│   │                            not in repo)
│   └── processed/
│       └── listings.db          SQLite star-lite database
│                                (local only, rebuilt by script,
│                                not in repo)
├── outputs/
│   ├── real_estate_price_analysis_SAMPLE.xlsx
│   │                            The deliverable: Dashboard,
│   │                            Listings, Area / Type Analysis
│   ├── price-analysis.md        Findings report, 3 findings
│   ├── area_price_summary.csv   Sale listings by ZIP, 10 rows
│   └── type_price_summary.csv   Sale listings by type, 5 rows
├── sql/
│   └── schema.sql               Star-lite DDL + area summary view
└── src/
    ├── scrape_nestly.py         Search + detail scraper,
    │                            0.5 s delay, named User-Agent
    ├── build_sqlite.py          Loads the CSV into SQLite
    ├── analyze.py               Findings report + summary CSVs
    ├── build_workbook.py        Builds the 4-sheet workbook
    │                            with live formulas and chart
    └── checks.py                48 checks over every stage
```

How the files connect, in one line each:

- `scrape_nestly.py` writes the CSV, the JSON, and the local HTML snapshots. Nothing else fetches data.
- `build_sqlite.py` reads the CSV and `sql/schema.sql` and writes the local database.
- `analyze.py` reads the database and the JSON metadata and writes the report and both summary CSVs.
- `build_workbook.py` reads the CSV and the summary CSVs and writes the workbook. It is the only file that creates the deliverable.
- `checks.py` reads the CSV, JSON, database, summaries, workbook, and docs. It writes nothing.
- `README.md` is the short version of this document. I left it untouched when adding this file.

That is the whole project. One market search in, a priced market out: scrape completely, store cleanly, keep sale, pending, and rent apart, label thin counts thin, and let a checks script keep every number honest.
