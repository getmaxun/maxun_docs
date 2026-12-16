---
id: sdk-scrape
title: "Python: Scrape Websites to Markdown & HTML"
description: "Scrape any webpage or PDF to Markdown, HTML, text, links, screenshots, AI summaries or structured JSON with the Maxun Python SDK."
sidebar_label: "Scrape"
sidebar_position: 2
---

# Scrape

A scrape robot turns a web page into clean Markdown, HTML, plain text, a list of links, an AI summary, screenshots or (on Maxun Cloud) structured JSON. On Maxun Cloud it also reads PDFs.

```python
from maxun import Maxun

async with Maxun() as maxun:
    robot = await maxun.scrape("Example page", "https://example.com")
    result = await robot.run()
    print(result.markdown)
```

`maxun.scrape(name, url)` saves the robot on your account. Run it again any time with `await robot.run()`.

## Output formats

Choose what you want back with `formats`. The default is `["markdown"]`.

| Format | Read it from | What you get |
|---|---|---|
| `markdown` | `result.markdown` | The page as clean Markdown, ready for an LLM |
| `html` | `result.html` | The page's HTML, cleaned |
| `rawHtml` | `result.raw_html` | The page's full HTML without any cleaning |
| `text` | `result.text` | The page's visible text |
| `links` | `result.links` | Every link on the page |
| `summary` | `result.summary` | An AI-written summary of the page |
| `screenshot-visible` | `result.screenshots` | A screenshot of the visible part of the page |
| `screenshot-fullpage` | `result.screenshots` | A screenshot of the whole page |
| `json` | `result.json` | (Cloud only) Structured data shaped by `json_options`. See [JSON format](#json-format) |

Ask for as many formats as you need in one robot:

```python
robot = await maxun.scrape(
    "Pricing page",
    "https://example.com/pricing",
    formats=["markdown", "links", "screenshot-fullpage"],
)

result = await robot.run()

print(result.markdown)
print(result.links)
print(result.screenshots)
```

### Summary

`summary` adds a short AI-written summary next to the other formats:

```python
robot = await maxun.scrape(
    "Blog post",
    "https://blog.example.com/post",
    formats=["markdown", "summary"],
)

result = await robot.run()
print(result.summary)
```

## JSON format

:::info Maxun Cloud only
The `json` format is available on Maxun Cloud only. Against self-hosted Maxun, the SDK raises `CloudOnlyError` before sending anything.
:::

Add `"json"` to `formats` and say what to extract in `json_options`: a `prompt`, a JSON `schema`, or both. The result is a dict in `result.json`.

```python
robot = await maxun.scrape(
    "Pricing data",
    "https://example.com/pricing",
    formats=["json"],
    json_options={
        "prompt": "Every plan with its name, monthly price in USD and whether it has SSO",
        "schema": {
            "type": "object",
            "properties": {
                "plans": {
                    "type": "array",
                    "items": {
                        "type": "object",
                        "properties": {
                            "name": {"type": "string"},
                            "monthlyPrice": {"type": "number"},
                            "sso": {"type": "boolean"},
                        },
                        "required": ["name"],
                    },
                },
            },
        },
    },
)

result = await robot.run()
print(result.json["plans"])
```

- `prompt` alone is enough: Maxun works out the shape of the result from it. Up to 5,000 characters.
- `schema` must have `"type": "object"` at the top and uses the [supported JSON Schema keywords](/robot/agent#json-schema), up to 32 KB.
- `schema` can also be a [Pydantic](https://docs.pydantic.dev) model class; the SDK sends its `model_json_schema()`.
- `"json"` without `json_options`, or `json_options` without `"json"`, raises `ValueError`. Pass the format as the string `"json"`, not as a dict in `formats`.

```python
from pydantic import BaseModel

class Product(BaseModel):
    name: str
    price: float
    in_stock: bool | None = None

robot = await maxun.scrape(
    "Product", "https://shop.example.com/item/42",
    formats=["markdown", "json"],
    json_options={"schema": Product},
)
```

If extraction fails on a run, `result.json` is `None` and the run has a `json_extraction_failed` notice. Each scrape with a `json` result costs 4 credits on top of the page. See [JSON Format](/robot/json-extraction) for limits.

## PDFs

:::info Maxun Cloud only
PDF parsing is available on Maxun Cloud only. Setting `parse_pdf` or `max_pdf_pages` against self-hosted Maxun raises `CloudOnlyError`.
:::

When the URL is a PDF, Maxun downloads it and returns it in your formats (`markdown`, `html`, `text`, `links`, `summary`, `json`; not screenshots or `rawHtml`). It costs 1 credit per parsed page.

```python
robot = await maxun.scrape(
    "Annual report", "https://example.com/reports/annual-2025.pdf",
    formats=["markdown", "summary"],
    page_options={"max_pdf_pages": 20},
)

result = await robot.run()
print(result.markdown)
```

Parsing is on by default; pass `page_options={"parse_pdf": False}` to turn it off. The run's metadata has `contentType: "application/pdf"`, `numPages` and, when the document was cut off at `max_pdf_pages`, `totalPages`. See [PDF Parsing](/robot/pdf-parsing) for limits and error codes.

## Smart Queries

A Smart Query is a question about the page. Maxun scrapes the page, then an LLM answers your question on every run.

```python
robot = await maxun.scrape(
    "Pricing plans",
    "https://example.com/pricing",
    smart_queries="List every plan with its monthly price.",
)

result = await robot.run()
print(result.smart_query_result)
```

You can also ask a different question for a single run, without changing the robot:

```python
result = await robot.run(smart_queries="Which plan includes SSO?")
print(result.smart_query_result)
```

:::note
`summary` and Smart Queries use an LLM. On Maxun Cloud this is handled for you. On self-hosted Maxun, add the [LLM settings](#llm-settings-self-hosted) below.
:::

## Options

| Option | Default | Description |
|---|---|---|
| `formats` | `["markdown"]` | Output formats (see above) |
| `json_options` | none | (Cloud only) `{"prompt": ..., "schema": ...}` for the `json` format. See [JSON format](#json-format) |
| `smart_queries` | none | A question an LLM answers about the page on every run |
| `monitor` | `False` | Compare every run with the previous one. See [Monitoring](./sdk-monitoring) |
| `page_options` | none | How the page is loaded and cleaned. See [Page options](#page-options) |
| `llm_provider`, `llm_model`, `llm_api_key`, `llm_base_url` | none | Self-hosted Maxun only, see below |

## Page options

`page_options` controls how the page is loaded and cleaned. Pass a `ScrapePageOptions`, or a dict with snake_case or camelCase keys. It is sent to Maxun as `scrapeOptions`. Leave an option out to keep the default.

```python
from maxun import Cookie, ScrapePageOptions

robot = await maxun.scrape(
    "Pricing (mobile)", "https://example.com/pricing",
    formats=["markdown", "rawHtml"],
    page_options=ScrapePageOptions(
        wait_for_selector=".price", wait_for=1000, exclude_tags=["nav", "footer"],
        headers={"Accept-Language": "en-US"}, cookies=[Cookie("consent", "yes")],
        mobile=True, block_ads=True,
    ),
)
result = await robot.run()
print(result.raw_html)

await robot.set_page_options({"only_main_content": False})  # change later; None clears them
```

| Option | Description | Limits |
|---|---|---|
| `only_main_content` | Keep only the main content (default `true`) | |
| `wait_for` | Extra milliseconds to wait once the page is ready | 0 to 60000 |
| `wait_for_selector` | CSS selector to wait for | Up to 500 characters |
| `timeout` | Navigation timeout in milliseconds (default 30000) | 1000 to 120000 |
| `include_tags` / `exclude_tags` | CSS selectors to keep only / remove before `html` and `markdown` are built | Up to 50 each, 500 characters each |
| `headers` | Extra HTTP headers | Up to 50, values up to 4096 characters; not `Host`, `Content-Length` or `Cookie` |
| `cookies` | `Cookie(name, value, domain=None, path=None)` or dicts; `domain` defaults to the page's host | Up to 100 |
| `block_ads` | Block requests to common ad and tracker hosts | |
| `mobile` | Phone viewport and user agent (scrape only) | |
| `parse_pdf` | (Cloud only) Parse the URL when it is a PDF (default `True`; `False` for crawls) | |
| `max_pdf_pages` | (Cloud only) Parse at most this many pages of each PDF (default 50) | 1 to 500 |

The SDK checks these before sending anything: a wrong type raises `TypeError`, a value out of range or an unknown option raises `ValueError`. See [Scrape](/robot/scrape#page-options) for details.

## Running a scrape robot

```python
result = await robot.run()
```

`run()` waits until the page is scraped and returns the result. You can change the formats for a single run:

```python
result = await robot.run(formats=["html"])
print(result.html)
```

On Maxun Cloud, you can also pass `json_options` for one run. It replaces the robot's own `json_options` for that run:

```python
result = await robot.run(formats=["json"], json_options={"prompt": "Only the plan names"})
print(result.json)
```

To change the robot itself, use `set_json_options()`. Pass `formats` to add or drop `"json"` in the same update, and `None` to clear the options:

```python
await robot.set_json_options({"prompt": "Plan names and monthly prices"}, formats=["markdown", "json"])
await robot.set_json_options(None, formats=["markdown"])   # stop extracting JSON
```

If the run fails, `run()` raises `RunFailedError`. See [Robot Management](./sdk-robot) for run history, schedules and webhooks.

## LLM settings (self-hosted)

Self-hosted Maxun has no built-in LLM, so `summary` and Smart Queries need one (the `json` format is Maxun Cloud only):

```python
robot = await maxun.scrape(
    "Pricing plans",
    "https://example.com/pricing",
    smart_queries="List every plan with its monthly price.",
    llm_provider="anthropic",        # "anthropic", "openai" or "ollama"
    llm_api_key="your-llm-api-key",  # required for anthropic and openai
    llm_model="claude-sonnet-4-5",   # optional
)
```

:::caution
Do not pass `llm_*` options on Maxun Cloud. Cloud manages the model for you and rejects them.
:::

## Examples

### Feed a RAG pipeline

```python
robot = await maxun.scrape("Docs guide", "https://docs.example.com/guide")
result = await robot.run()

create_embeddings(result.markdown)
```

### Scrape several pages

Give each robot its own name:

```python
pages = {
    "Post: Launch week": "https://blog.example.com/launch-week",
    "Post: Pricing update": "https://blog.example.com/pricing-update",
}

for name, url in pages.items():
    robot = await maxun.scrape(name, url)
    result = await robot.run()
    save_to_database(url, result.markdown)
```

### Use an existing robot

```python
robot = await maxun.robots.find("Pricing plans")   # by name
result = await robot.run()
```

List your scrape robots with `await maxun.scrape.list()`. See [Robot Management](./sdk-robot) for everything else you can do with a robot.