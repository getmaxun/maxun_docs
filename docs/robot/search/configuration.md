---
id: search-configuration
title: "Search Configuration: Modes, Limits & Time Filters"
description: "Configure Maxun search robots: query, result limit, discover or scrape mode, and time filters (day, week, month, year)."
sidebar_label: "Configuration"
sidebar_position: 2
---

# Search Configuration

Configure how your search robot queries and processes search results.

<!-- ![Search Configuration Settings](search_config.png) -->

## Search Query

**Query**
- Enter your search terms in natural language
- Same as you would type in a search engine
- Be specific for better results
- Example: "Latest AI Breakthroughs 2025"

## Result Limits

**Limit**
- Maximum number of search results to process
- Results are returned in order of search engine ranking
- Typical range: 5-50 results

> **Note:** The actual number of results may be lower if fewer results are available for your query.

On Maxun Cloud, `limit` is lowered to at most **100** results.

## Search Mode

Choose how deeply you want to process search results:

**Discover Mode**
- Returns only search result metadata
- Use when you need URLs and descriptions

**Scrape Mode**
- Navigates to each result page and extracts full content
- Use when you need complete page content

<!-- ![Mode Comparison](mode_comparison.png) -->

## Time Filters

Filter search results by when they were published or indexed.

**Time Range Options:**
- **Day**: Results from the last 24 hours
- **Week**: Results from the last 7 days
- **Month**: Results from the last 30 days
- **Year**: Results from the last 12 months
- **All time**: No time restriction (default)

Great for finding recent news, fresh content, or timely information.

## Country and Language

:::info Maxun Cloud only
Country and language filters are available on Maxun Cloud only.
:::

Localise results with two more filters, set in the **Configuration** section of the dashboard or in `filters` in the API:

| Filter | Dashboard | Description |
|---|---|---|
| `filters.country` | Country | Two-letter ISO 3166-1 alpha-2 country code, e.g. `"us"`, `"de"`, `"gb"` |
| `filters.lang` | Language | Two-letter ISO 639-1 language code, e.g. `"en"`, `"de"` |

Codes are case-insensitive and stored lowercase. Any other value is rejected with a `400`.

```javascript
{
  query: "KI Nachrichten",
  filters: { timeRange: 'week', country: 'de', lang: 'de' }
}
```

## Page Options

:::info
Page options for search are available on self-hosted Maxun and Maxun Cloud. `concurrency` and the per-result `metadata` object are available on Maxun Cloud only.
:::

In **scrape mode**, every result page can be loaded and cleaned with the same options as [Scrape](/robot/scrape#page-options) (`onlyMainContent`, `waitFor`, `waitForSelector`, `timeout`, `includeTags`, `excludeTags`, `headers`, `cookies`, `blockAds`; not `mobile`), sent as `searchConfig.scrapeOptions` (`pageOptions` / `page_options` in the SDKs).

`concurrency` sets how many result pages are scraped in parallel: 1 to 10, default 3, capped by your plan when the run starts (see the [plan limits](/robot/crawl#external-links-query-parameters-and-concurrency)).

The `rawHtml` output format is available for scraped result pages. On Maxun Cloud, each scraped result page also has a `metadata` object (`statusCode`, `finalUrl`, `title`, `description`, `language`, `creditsUsed`).

## JSON Format and PDFs

:::info Maxun Cloud only
The `json` format and PDF parsing are available on Maxun Cloud only.
:::

In **scrape mode**:

- Add `json` to `searchConfig.outputFormats` and set `searchConfig.jsonOptions` to a `prompt`, a `schema` or both, to get a `json` object for every result page. Each result with a `json` result costs 4 extra credits. Discover mode doesn't open pages, so `json` is rejected there. See [JSON Format](/robot/json-extraction).
- Results that are PDFs are parsed instead of skipped, at 1 credit per parsed PDF page. Set `parsePdf: false` in `searchConfig.scrapeOptions` to skip them, or lower `maxPdfPages` (default 50). See [PDF Parsing](/robot/pdf-parsing).

```javascript
{
  query: "solar panel efficiency report filetype:pdf",
  mode: 'scrape',
  limit: 5,
  outputFormats: ['markdown', 'json'],
  jsonOptions: { prompt: 'Report title, publisher and the headline efficiency figure' },
  scrapeOptions: { maxPdfPages: 20 }
}
```

## Example Configurations

**Quick Research (Discover Mode)**
```javascript
{
  query: "react performance optimization",
  limit: 10,
  mode: 'discover',
  filters: {
    timeRange: 'year'
  }
}
```

**Deep Content Analysis (Scrape Mode)**
```javascript
{
  query: "machine learning tutorials",
  limit: 20,
  mode: 'scrape',
  filters: {
    timeRange: 'month'
  }
}
```

**Breaking News Monitoring**
```javascript
{
  query: "artificial intelligence regulations",
  limit: 15,
  mode: 'scrape',
  filters: {
    timeRange: 'day'
  }
}
```

**Competitive Research**
```javascript
{
  query: "best crm software for startups",
  limit: 30,
  mode: 'scrape',
  filters: {
    timeRange: 'year'
  }
}
```

## Tips for Better Results

**Write Clear Queries**
- Be specific about what you're looking for
- Include relevant keywords and context
- Use quotes for exact phrases

**Choose the Right Mode**
- Use discover mode for URL collection and quick research
- Use scrape mode when you need full content for AI processing or analysis

**Apply Time Filters**
- Use recent time filters for news and trending topics
- Use longer time ranges for evergreen content and comprehensive research

**Set Appropriate Limits**
- Start with smaller limits (5-10) to test your query
- Increase limits for comprehensive research
