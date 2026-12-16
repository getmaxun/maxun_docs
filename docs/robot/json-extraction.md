---
id: json-extraction
title: "JSON Format: Turn Any Page into Structured JSON"
description: "Add the json format to scrape, crawl and search robots to get structured data from every page, shaped by a prompt, a JSON Schema or both."
sidebar_label: JSON Format
sidebar_position: 3
---
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# JSON Format

:::info Maxun Cloud only
The `json` format is available on Maxun Cloud only. The Node and Python SDKs throw `CloudOnlyError` before sending anything when you use it against self-hosted Maxun.
:::

Add `json` to a robot's formats and an AI model reads each scraped page and returns structured data, shaped by a prompt, a [JSON Schema](#schema) or both. It works wherever you choose formats for a page:

- [Scrape](/robot/scrape) robots: one object for the page.
- [Crawl](/robot/crawl) robots: one object per crawled page.
- [Search](/robot/search/search-configuration) robots in `scrape` mode: one object per result page.
- [Batch Scrape](/robot/batch-scrape#json-format) robots: one object per URL in the list.
- [PDFs](/robot/pdf-parsing) found by any of these: one object per document.

Unlike [Smart Queries](/robot/scrape#smart-queries), which answer a question in text, `json` returns data you can store or feed to code directly. Unlike [Extract](/category/extract) robots, there's nothing to record: the same prompt or schema works on every page.

## How It Works

1. Choose **JSON (AI extraction)** in the format list, or add `"json"` to `formats` / `outputFormats` in the API.
2. Describe what you want with a **prompt**, a **schema**, or both, in `jsonOptions`.
3. Run the robot. Each page is captured as Markdown, then the model extracts the data from it. The result is in a `json` field.

`json` can be combined with any other format. If you ask for `json` without `markdown`, Maxun still reads the page's Markdown for the model but doesn't return it.

## `jsonOptions`

| Field | Description |
|---|---|
| `prompt` | What to extract, in plain English. Up to 5,000 characters |
| `schema` | A [JSON Schema](#schema) for the result, with `type: "object"` at the top |

`json` needs a `prompt`, a `schema`, or both. Sending `json` without either, `jsonOptions` without `json` in the formats, or keys other than `prompt` and `schema` (such as `systemPrompt`), is rejected with a `400`.

```json
{
  "url": "https://example.com/pricing",
  "formats": ["markdown", "json"],
  "jsonOptions": {
    "prompt": "Every plan with its name, monthly price in USD and whether it has SSO",
    "schema": {
      "type": "object",
      "properties": {
        "plans": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "name": { "type": "string" },
              "monthlyPrice": { "type": "number" },
              "sso": { "type": "boolean" }
            },
            "required": ["name"]
          }
        }
      }
    }
  }
}
```

The API also accepts the format as an object, `{ "type": "json", "prompt": "…", "schema": { … } }`, inside `formats`. It is turned into `"json"` plus `jsonOptions` when the robot is saved, and is always returned that way. Sending both the object form and `jsonOptions` is a `400`. The Node and Python SDKs only take the string `"json"` with `jsonOptions` / `json_options`.

### Prompt only

With only a `prompt`, Maxun works out the shape of the result **once per run**, from your prompt and the first page, and uses it for every page. A crawl or search therefore returns the same keys on every page, so the rows are easy to put in a table.

### Schema

A `schema` fixes the exact keys and types. It uses the same JSON Schema subset as [agents](/robot/agent#json-schema):

- Supported keywords: `type`, `properties`, `items`, `required`, `enum`, `description`, `title`, `format`, `additionalProperties` (boolean) and `$schema`. References (`$ref`), combinators and conditionals are rejected with a `400`.
- The top level must be `type: "object"`.
- Up to 32 KB, 6 levels of nesting and 200 properties.
- In multipart or form bodies, send it as JSON text.

Values are converted to the schema's types where possible (for example `"$19.99"` to `19.99` for a `number`). Data that still doesn't match is returned anyway, and the mismatch is reported in the run's [notices](/runs#notices-and-truncation).

With both a prompt and a schema, the schema sets the shape and the prompt tells the model what to look for.

## Output

### Scrape

The run's `data.json` holds the object, or `null` if extraction failed:

```json
{
  "data": {
    "markdown": "# Pricing\n…",
    "json": {
      "plans": [
        { "name": "Starter", "monthlyPrice": 19, "sso": false },
        { "name": "Pro", "monthlyPrice": 99, "sso": true }
      ]
    }
  }
}
```

### Crawl, search and batch scrape

Each page in `crawlData`, each scraped result in `searchData`, and each batch scrape document has its own `json`:

```json
{
  "metadata": { "url": "https://example.com/blog/launch", "title": "Launch week", "creditsUsed": 5 },
  "markdown": "…",
  "json": { "title": "Launch week", "author": "Ada Lovelace", "publishedAt": "2026-10-01" }
}
```

### When extraction fails

The page itself is always delivered. If the model returns no valid JSON, or the page takes longer than 120 seconds to extract, `json` is `null`, the page has a `warning`, the run gets a `json_extraction_failed` [notice](/runs#notices-and-truncation), and the extra JSON credits are not charged.

## Credits

`json` costs **4 credits on top of the page price**, only for pages with a `json` result:

| Page | Without `json` | With `json` |
|---|---|---|
| Web page | 1 | 5 |
| PDF of N parsed pages | N | N + 4 (per document, not per PDF page) |
| `json` is `null` | | No extra credits |

Each crawl page, search result and batch scrape document shows what it cost in `metadata.creditsUsed`. See [PDF Parsing](/robot/pdf-parsing#credits) for PDF pricing.

## Limits

| Limit | Value |
|---|---|
| `prompt` | 5,000 characters |
| `schema` | 32 KB, 6 levels of nesting, 200 properties |
| Page content read by the model | Up to 4 chunks of 12,000 characters of Markdown per web page (about 48,000 characters), up to 8 chunks per PDF, split at page boundaries. Longer content is cut and a `context_truncated` notice is added |
| Result size | 256 KB per page. A larger result becomes `null` with a `warning` |
| Time per page | 60 seconds per model call, 120 seconds per page |
| Pages extracted at once | 4 per run |

- In search robots, `json` needs `mode: "scrape"`. Discover mode doesn't open pages, so it is rejected with a `400`.
- The model is managed by Maxun Cloud: `llmProvider` and the other `llm*` options are rejected.
- Page content is treated as data, never as instructions to the model.

## Start a Run with Different Options

When you start a run (`POST /robots/{id}/runs` in the [API](/api/cloud-api#start-a-run), `robot.run()` in the SDKs), you can add `json` to the formats and pass a `jsonOptions` for that run only. It **replaces** the robot's own `jsonOptions` for the run; the robot is not changed.

```bash
curl -X POST https://app.maxun.dev/api/v1/robots/ROBOT_ID/runs \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "formats": ["json"], "jsonOptions": { "prompt": "Only the plan names" } }'
```

## Examples

<Tabs groupId="lang" queryString>
  <TabItem value="curl" label="cURL">

```bash
# Scrape robot
curl -X POST https://app.maxun.dev/api/v1/robots/scrape \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com/pricing",
    "formats": ["json"],
    "jsonOptions": { "prompt": "Every plan with its name and monthly price" }
  }'

# Crawl robot
curl -X POST https://app.maxun.dev/api/v1/robots/crawl \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com/blog",
    "crawlConfig": {
      "mode": "path",
      "limit": 20,
      "outputFormats": ["markdown", "json"],
      "jsonOptions": { "prompt": "Post title, author and publication date" }
    }
  }'
```

  </TabItem>
  <TabItem value="node" label="Node.js">

```javascript
import { Maxun } from 'maxun-sdk';

const maxun = new Maxun();

const robot = await maxun.scrape('Pricing plans', 'https://example.com/pricing', {
  formats: ['json'],
  jsonOptions: {
    schema: {
      type: 'object',
      properties: {
        plans: {
          type: 'array',
          items: {
            type: 'object',
            properties: { name: { type: 'string' }, monthlyPrice: { type: 'number' } },
          },
        },
      },
    },
  },
});

const result = await robot.run();
console.log(result.json);
```

  </TabItem>
  <TabItem value="python" label="Python">

```python
from maxun import Maxun

async with Maxun() as maxun:
    robot = await maxun.crawl(
        "Blog posts", "https://example.com/blog",
        mode="path", limit=20,
        formats=["markdown", "json"],
        json_options={"prompt": "Post title, author and publication date"},
    )
    result = await robot.run()
    for page in result.crawl_data:
        print(page["metadata"]["url"], page.get("json"))
```

  </TabItem>
</Tabs>

See the SDK pages for more: [Node.js](/sdk/node-sdk/sdk-scrape#json-format) and [Python](/sdk/python-sdk/sdk-scrape#json-format). In the [MCP server](/mcp/tools), pass `json_options` to `maxun_scrape`, `maxun_crawl` and `maxun_search`.
