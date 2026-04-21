# Werk.nl Scraper - Dutch Government Job Board

Extract structured data from [werk.nl](https://werk.nl) — werk.nl - the official Dutch government job board (UWV) with 278k+ vacatures. Contact enrichment with recruiter details, salary min/max, and incremental change tracking across runs.

**[Werk.nl Scraper - Dutch Government Job Board on Apify →](https://apify.com/blackfalcondata/werk-scraper?fpr=1h3gvi)**

---

## Key features

**Search with filters** — Search by keyword and location. Filter by contract type, education level, sort by, and more.

**Detail enrichment** — Fetch full job descriptions, salary data, employer profiles, contact information for each listing.

**Incremental mode** — Only get new or changed listings since your last run. Content hash per listing — no duplicates, no re-processing.

**Change classification** — Track cross-run repost detection across runs. Build audit trails of how listings evolve over time.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Description truncation** — Cap description length per listing to control output size and cost.

**Result cap** — Stop after N listings (up to 10.000). Set to 0 for the full catalog.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Every listing returns the same schema with consistent field naming. All fields always present — `null` when unavailable, never omitted.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured listings from werk.nl on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor listings, track trends, and analyze market dynamics with structured, deduplicated data from werk.nl.

**Change monitoring**
Run daily or hourly in incremental mode to capture only new, updated, or expired listings. Perfect for price-tracking, churn analysis, and alerting pipelines.

**Compensation benchmarking**
Aggregate salary ranges across roles, industries, and locations on werk.nl to inform pricing decisions, hiring plans, or candidate negotiations.

**Lead generation**
Extract employer contact details alongside listings to build outreach lists for recruiters, staffing agencies, or B2B sales teams.

**AI / LLM training data**
Structured JSON per listing is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "query": "developer",
  "maxResults": 10,
  "includeDetails": true
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `query` | string | — | Job title, keyword, or reference number. Leave empty to browse all vacatures. |
| `location` | string | — | City name or postcode (e.g. 'Amsterdam' or '1012WZ'). |
| `distance` | integer | — | Search radius in kilometers from the location. Only used when location is set. |
| `contractType` | enum | `""` | Filter by contract type. |
| `educationLevel` | enum | `""` | Filter by minimum education level. |
| `sortBy` | enum | `"datum"` | Sort order for search results. |
| `daysOld` | integer | — | Only return vacatures modified within the last N days. |
| `maxResults` | integer | `25` | Maximum number of results (0 = unlimited). |
| `includeDetails` | boolean | `true` | Fetch full job details (description, salary, contact info, apply URL). Disable for faster SERP-only scraping. |
| `descriptionMaxLength` | integer | `0` | Truncate description to N characters. 0 = no truncation. |
| `compact` | boolean | `false` | Core fields only — optimized for AI agents, MCP servers, and token-limited workflows. |
| `incrementalMode` | boolean | `false` | Track changes across runs. Only emits NEW and UPDATED vacatures. |
| `stateKey` | string | — | Unique identifier for tracked universe. Required when incrementalMode is enabled. |
| `skipReposts` | boolean | `false` | Exclude listings detected as reposts of previously seen jobs. |

---

## Output fields

Every listing returns the same 40-field schema. Missing values are `null` — never omitted.

- `jobId`
- `referenceNumber`
- `title`
- `companyName`
- `companyWebsite`
- `profession`
- `location`
- `postcode`
- `address`
- `workLocationType`
- `contractType`
- `requiredEducation`
- `minHours`
- `maxHours`
- `salary`
- `salaryMin`
- `salaryMax`
- `salaryType`
- `description`
- `descriptionText`
- `functionName`
- `startDate`
- `endDate`
- `workTimeType`
- `contactEmail`
- `contactPhone`
- `contactName`
- `applyUrl`
- `externalId`
- `postedDate`
- `modifiedDate`
- `expirationDate`
- `postedDirectly`
- `source`
- `isInternship`
- `isLearningPosition`
- `requiredExperience`
- `portalUrl`
- `scrapedAt`
- `changeType`

---

## Sample output

One object per listing. Here is a real example from a production run:

```json
{
  "jobId": "adcf752d554393a41f1c7f43ba9ee0d6934bf721b2bded9233e54bf53c687710",
  "referenceNumber": 42212975,
  "title": "Pannendekker",
  "companyName": "Vakaturemarkt Personeelsdiensten",
  "companyWebsite": "www.vakaturemarkt.nl",
  "profession": "Pannendekker",
  "location": "ZWAAG",
  "postcode": "1689AK",
  "address": "De Factorij 45, 1689AK ZWAAG",
  "workLocationType": "Wisselende werklocatie",
  "contractType": "Vast",
  "requiredEducation": "Niet opgegeven"
}
```

*Truncated — full records contain 40 fields. See Output fields for the complete schema.*

**[Try Werk.nl Scraper - Dutch Government Job Board now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/werk-scraper?fpr=1h3gvi)**

---

## Pricing

Pay only for what you extract. No subscription required — Apify's free $5 credit covers thousands of results.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.005 |
| Result | $0.001 |

See the [actor on Apify](https://apify.com/blackfalcondata/werk-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape werk.nl?**
Use this actor on Apify to extract structured data from werk.nl. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get werk.nl data as JSON, CSV, or Excel?**
The actor writes each listing to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape werk.nl?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check werk.nl's terms of service for your specific use case.

**How much does it cost?**
Pay-per-event pricing — you only pay for listings extracted. Apify's free $5 credit is enough to run thousands of results before you pay anything.

**How does incremental mode work?**
Each listing gets a content hash. On subsequent runs, only new or changed listings are emitted — saving time, compute, and storage. Expired listings can be tracked separately.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

- [StepStone Scraper](https://apify.com/blackfalcondata/stepstone-scraper?fpr=1h3gvi) — Job listings from 18 European portals
- [Indeed Job Scraper](https://apify.com/blackfalcondata/indeed-job-scraper?fpr=1h3gvi) — Indeed job listings with salary data
- [Glassdoor Job Scraper](https://apify.com/blackfalcondata/glassdoor-job-scraper?fpr=1h3gvi) — Glassdoor listings with company ratings
- [Arbeitsagentur Scraper](https://apify.com/blackfalcondata/arbeitsagentur-scraper?fpr=1h3gvi) — Germany's official job portal (1M+ listings)
- [SEEK Scraper](https://apify.com/blackfalcondata/seek-scraper?fpr=1h3gvi) — Australia & NZ's largest job board
- [Naukri Scraper](https://apify.com/blackfalcondata/naukri-scraper?fpr=1h3gvi) — India's largest job portal

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [Werk.nl Scraper - Dutch Government Job Board](https://apify.com/blackfalcondata/werk-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026 04*
