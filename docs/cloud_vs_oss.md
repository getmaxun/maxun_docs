---
id: cloud-vs-oss
title: Maxun Cloud vs Self-Hosted Open Source
description: "Compare Maxun Cloud with the free self-hosted open-source edition: anti-bot, CAPTCHA bypass, Deep Extraction, integrations, support and more."
sidebar_position: 15
sidebar_label: Cloud vs Open Source
---

Maxun is available in two ways: **Maxun Cloud** and **Self-Hosted Open Source**.

Both provide the core Maxun platform for turning websites into structured data  -  including extraction, crawling, scraping, search, monitoring, APIs, SDKs, CLI, and MCP.

The difference is what happens when you need to run those workflows **reliably at scale**.

**Maxun Cloud adds managed browser infrastructure, anti-bot capabilities, advanced extraction, pre-built robots, collaboration, and operational features  -  so you can focus on what data you want rather than running the infrastructure required to collect it.**

Self-hosting gives you complete control over the infrastructure and is ideal when you want to run Maxun yourself, customize the deployment, or bring your own proxies and infrastructure.

## At a Glance

| Capability                                | Maxun Cloud |     Self-Hosted Open Source    |
| :---------------------------------------- | :---------: | :----------------------------: |
| Core extraction, scraping & crawling      |      ✅      |                ✅               |
| API, SDK & CLI                            |      ✅      |                ✅               |
| MCP                                       |      ✅      |                ✅               |
| Search                                    |      ✅      |                ✅               |
| Monitoring                                |      ✅      |                ✅               |
| Document extraction                       |      ✅      |                ✅               |
| Page options (wait, selectors, headers, cookies, mobile, ad blocking) | ✅ | ❌ |
| `rawHtml` output and page metadata        |      ✅      |                ❌               |
| One-call scrape API with cache            |      ✅      |                ❌               |
| Crawl/search validation and server caps   |      ✅      |                ❌               |
| Crawl external links, query dedupe & concurrency | ✅ | ❌ |
| Search country & language filters         |      ✅      |                ❌               |
| Search monitoring                         |      ✅      |                ❌               |
| Extraction notices & truncation warnings  |      ✅      |                ❌               |
| Run error codes & automatic retries       |      ✅      |                ❌               |
| Custom JSON Schema for AI extraction      |      ✅      |                ❌               |
| Documents from a URL                      |      ✅      |                ❌               |
| Deep Extraction                           |      ✅      |                ❌               |
| Robots from a prompt                      | ✅ [Agent](/robot/agent) (URL optional, finds the page, applies filters & sorting) | ✅ [AI Mode](/robot/extract/llm-extraction) (reads the page you enter) |
| Extract behind login                      |      ✅ Managed Chrome Extension | ✅ Manual login via Recorder Mode |
| Automatic adaptation to website changes   |      ✅      |                ❌               |
| Managed stealth & anti-bot infrastructure |      ✅      |                ❌ Bring Your Own Proxy |
| Automatic proxy rotation                  |      ✅      |                ❌               |
| Captcha bypass                            |      ✅      |                ❌               |
| Long-running extraction infrastructure    |      ✅      | Depends on your infrastructure |
| Teams & collaboration                     |      ✅      |                ❌               |
| Managed notifications                     |      ✅      |                ❌               |
| Priority support                          |      ✅      |                ❌               |

## What You Get With Maxun Cloud

### Managed infrastructure for difficult websites

Cloud is designed for extraction workloads where simply running a browser is not enough.

Maxun Cloud manages the infrastructure needed to run browser-based extraction reliably, including:

* **Stealth enabled by default** to reduce blocking on websites with bot detection
* **Automatic proxy rotation**
* **Managed anti-bot infrastructure**
* **Captcha bypass**
* Long-running extraction jobs
* Infrastructure that scales with your workloads

You don't need to source proxies, configure browser infrastructure, or build your own system for handling websites that actively try to block automation.

With self-hosting, you control this infrastructure yourself. You can bring your own proxy and configure your own stealth and deployment setup.

> **In short:** Cloud handles the infrastructure required to make extraction work reliably. Self-hosting gives you the tools to build and operate that infrastructure yourself.

[Learn more about Stealth →](/stealth)
[Learn more about BYOP →](/byop)

## Advanced Extraction

Cloud also unlocks extraction capabilities that are not available in the open-source edition.

### Deep Extraction

**Deep Extraction** lets a robot automatically follow items from a list or search page into their individual detail pages and extract data from both.

For example:

```text
Product listing
    ↓
Product 1 → details
Product 2 → details
Product 3 → details
...
    ↓
Complete structured dataset
```

This is useful for product catalogs, business directories, job boards, marketplaces, and other websites where the data you need is spread across listing and detail pages.

Deep Extraction is available exclusively in Maxun Cloud.

[Learn more about Deep Extraction →](/deep-extraction)

### Automatic adaptation

Cloud can automatically adapt extraction when a website's layout or structure changes.

Self-hosted Maxun also supports retraining extract robots, allowing you to update a robot when the website changes.

The difference is that Cloud provides the managed adaptive extraction experience, while self-hosted deployments give you the tools to retrain and maintain your robots yourself.

### Extract behind login

Maxun Cloud provides a managed Chrome Extension for securely sharing an authenticated browser session with Maxun.

This lets you authenticate to a website in your own browser and share the session with Maxun without manually entering or exposing your credentials to the platform. This is particularly useful for extracting data from authenticated websites while keeping the login flow simple.

With Self-Hosted Maxun, authenticated extraction uses the standard Recorder Mode flow. You manually log in through the recorder and the authenticated session is used for the robot.

Cloud is therefore better suited to recurring or production authenticated extraction where you want a managed login and session-sharing experience.


## Scraping, Crawling and Search Options

:::info Maxun Cloud only
Everything in this section is available on Maxun Cloud only.
:::

* **[Page options](/robot/scrape#page-options)**: `onlyMainContent`, `waitFor`, `waitForSelector`, `timeout`, `includeTags`, `excludeTags`, `headers`, `cookies`, `mobile` and `blockAds` for scrape, crawl and search robots, in the dashboard, API, SDK and MCP.
* **[`rawHtml` output and page metadata](/robot/scrape#page-metadata)**: the unprocessed page HTML, plus `statusCode`, `finalUrl`, `title`, `description` and `language` for every page, with retries for `429`/`5xx` responses.
* **[One-call scrape API](/api/cloud-api#scrape-a-page-in-one-call)**: `POST /api/v1/scrape` returns the data in the response, with an optional `maxAge` cache.
* **[Crawl options](/robot/crawl#external-links-query-parameters-and-concurrency)**: follow external links, ignore query parameters, and plan-based concurrency; configs are [validated](/robot/crawl#limits-and-validation) with caps of 1000 pages and depth 10.
* **[Search filters](/robot/search/search-configuration#country-and-language)**: country and language, [page options and concurrency](/robot/search/search-configuration#page-options) in scrape mode, up to 100 results.
* **[Search monitoring](/monitoring#search-monitoring)**: see which results were added, removed or changed.
* **[Notices and truncation](/runs#notices-and-truncation)**: every run says why each extraction stopped, with a warning when results were cut short.
* **[Run errors and retries](/runs#run-errors-and-retries)**: an `errorCode` on failed runs, and one automatic retry for timeouts, navigation and DNS failures.
* **[Run-time formats](/runs#run-time-formats)**: formats given when starting a run are added to the robot's own.
* **[Custom JSON Schema](/robot/agent#json-schema)**: fix the exact fields of agent and document extraction results.
* **[Documents from a URL](/robot/document#documents-from-a-url)**: create, run and update document robots from a public URL.

## AI-Powered Extraction

Both editions build Extract robots from a plain-English prompt, in different ways:

* **[Agents](/robot/agent)** on Cloud take a prompt and, optionally, a URL. An agent can find the right website itself, move to the page that holds the data, apply the site's own search, filters and sorting, answer a question about the data on every run, and check its result before it is saved. The model is managed for you.
* **[AI Mode](/robot/extract/llm-extraction)** in the open-source edition takes a URL and a prompt and extracts from that page only. It never opens other pages, except the page's own *Next* control when you ask for more items than the first page shows. You bring your own LLM: Anthropic, OpenAI or an OpenAI-compatible server, or Ollama.

[Agent vs AI Mode →](/robot/agent-vs-ai-mode)

## Monitoring

Both Cloud and Self-Hosted Maxun support monitoring for supported extraction workflows.

Maxun Cloud additionally supports Crawl Monitoring, allowing you to monitor entire websites and automatically detect changes across crawled pages.

Cloud also provides email alerts when monitored data changes.

Self-hosted Maxun currently does not include a built-in alerting system, so you can run monitoring workflows but must handle notifications yourself.

| Monitoring capability                      | Maxun Cloud | Self-Hosted Open Source |
| :----------------------------------------- | :---------: | :---------------------: |
| Full page monitoring (Scrape)              |      ✅      |            ✅            |
| Specific data monitoring (Extract)         |      ✅      |            ✅            |
| Prompt monitoring (AI Extract)             |      ✅      |            ✅            |
| Website / multiple-page monitoring (Crawl) |      ✅      |            ❌            |
| Search results monitoring (Search)         |      ✅      |            ❌            |
| Alerts                                     |      ✅      |            ❌            |


## Collaboration & Teams

Maxun Cloud is built for teams as well as individual users.

Cloud provides:

* Multiple workspaces
* Shared robots and runs
* Team members and roles
* Admin, Member, and Viewer permissions
* Shared API configuration
* Centralized usage across a team

Self-hosted Maxun is primarily designed around your own deployment and infrastructure. You are responsible for implementing additional organization-level infrastructure and access controls around your deployment.

[Learn more about Teams →](/teams-management)

## Integrations


Maxun integrates with both data tools and AI development frameworks.

Available integrations include:

| Integration       | What it enables                                                    |
| :---------------- | :----------------------------------------------------------------- |
| **Google Sheets** | Sync extracted data directly into Google Sheets                    |
| **n8n**           | Send extracted data directly into n8n workflows                    |
| **Airtable**      | Sync extracted data directly into an Airtable Base                 |
| **LangChain**     | Build AI-powered web scraping chains and agents with the Maxun SDK |
| **LangGraph**     | Build stateful, multi-step AI workflows with Maxun                 |
| **Vercel AI SDK** | Integrate Maxun into React and Next.js AI applications             |
| **OpenAI SDK**    | Use Maxun for web data retrieval through OpenAI function calling   |
| **Mastra**        | Build AI agent workflows with Maxun                                |
| **LlamaIndex**    | Build RAG applications using Maxun                                 |
| **OpenClaw**      | List and run Maxun robots from messaging apps                      |
| **Claude Code**   | List and run Maxun robots directly from your terminal              |

Cloud additionally provides managed integrations and infrastructure around these workflows, while self-hosting lets you control how everything is deployed and connected.

## What Self-Hosting Gives You

Self-hosting is not a limited version of Maxun. The open-source edition contains the core Maxun platform and gives you complete control over how it runs.

You can:

* Run Maxun on your own infrastructure
* Use the dashboard, API, SDK, CLI, and MCP
* Scrape, crawl, extract, search, and monitor websites
* Configure your own LLM provider
* Bring your own proxy infrastructure
* Customize the deployment
* Keep your data and infrastructure under your control

The trade-off is that **you operate the infrastructure yourself**.

That means you are responsible for things such as proxy configuration, scaling, browser infrastructure, anti-bot handling, deployment, monitoring, and operational reliability.

[Learn more about Self-Hosting →](/self-host)

## Which Should You Use?

### Choose Maxun Cloud if you want to:

* Start extracting data without managing infrastructure
* Extract from websites with bot detection
* Run extraction at scale
* Use automatic proxy rotation and managed anti-bot infrastructure
* Use Stealth without configuring it yourself
* Use Deep Extraction
* Use pre-trained Auto Robots
* Build more advanced AI extraction workflows
* Run long-running extraction jobs
* Monitor websites and receive managed notifications
* Collaborate with a team
* Centralized workspace management
* Get priority support

### Choose Self-Hosted Open Source if you want to:

* Run Maxun on your own infrastructure
* Have complete control over deployment and data
* Customize Maxun for your environment
* Bring your own proxy infrastructure
* Configure your own LLM providers
* Operate Maxun entirely within your own infrastructure
* Contribute to and extend the open-source project

## The Simple Difference

**Maxun Cloud is Maxun with the infrastructure and advanced capabilities managed for you.**

**Self-Hosted Open Source gives you the core Maxun platform and complete control over how you run it.**

Both let you turn websites into structured data. Cloud is designed for users who want to **focus on the data and workflows**, while self-hosting is designed for users who want to **own and operate the infrastructure themselves**.
