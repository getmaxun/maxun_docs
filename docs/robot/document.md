---
id: document
title: "Document Robots: Extract & Parse PDFs and Files"
description: "Extract specific fields from documents with a prompt, or convert PDFs and other files to clean Markdown, HTML or links. Available in the SDK and CLI."
sidebar_label: "Document"
---

# Document Robots

Maxun can work with documents in two ways:
1. **Structured Extraction**: Extract specific data fields from documents.
2. **Document Conversion**: Convert entire documents into a clean, structured format.

Note: Document robots are in beta.

## Supported Files

Document robots accept **PDF**, **CSV**, **XLSX**, **JPG**, **PNG**, and **DOCX** files, up to **10 MB**. For multi-sheet XLSX files, each sheet is treated as a separate page.

## Extract

Upload a PDF, CSV, XLSX, JPG, PNG or DOCX file and tell Maxun what information you want from it. Maxun figures out the structure automatically and saves it as a reusable robot — so you can run it on new documents any time.


### How Document Extraction Works

1. Upload a sample document (PDF, CSV, XLSX, JPG, PNG, or DOCX).
2. Describe what you want to extract (e.g. *"invoice number, vendor name, and total amount"*).
3. Maxun creates a robot that can extract those fields from any similar document.
4. Run the robot whenever you have a new file to process.

### When to Use Extract

- You need specific fields from documents like invoices, contracts, or offer letters.
- You receive the same type of document repeatedly and want to automate processing it.

---

## Parse

Upload a PDF, CSV, XLSX, JPG, PNG, or DOCX file and convert it into clean Markdown, HTML, a list of links, or an AI-generated summary. No configuration needed — just pick your format and run.


### How Document Parsing Works

1. Upload a document (PDF, CSV, XLSX, JPG, PNG, or DOCX).
2. Choose your output format - Markdown, HTML, Links, or Summary.
3. Maxun converts the document and makes it available for every run.

### Output Formats

- **Markdown** - The full document as clean, readable Markdown. Great for feeding into AI tools.
- **HTML** - The document as structured HTML.
- **Links** - Every URL found in the document, deduplicated.
- **Summary** - A concise, AI-generated summary of the document. Requires an LLM provider (Ollama, Anthropic, or an OpenAI-compatible provider), configured when you create the robot.

> Note: Self-hosted installations use your configured LLM. Ollama runs locally without an API key; hosted providers require an API key when creating the robot or via `ANTHROPIC_API_KEY` / `OPENAI_API_KEY` in your server environment. Maxun Cloud automatically selects the best AI for the task.

### When to Use Parse

- You want to feed a document into an AI tool or pipeline.
- You need the content of a document in a readable, structured format.


## Documents from a URL

:::info Maxun Cloud only
Reading documents from a public URL is available on Maxun Cloud only.
:::

Instead of uploading a file, you can give Maxun the public URL of a document and it downloads it for you.

- **Create** an extract or parse robot: choose **From URL** instead of **Upload file** in the dashboard, or send `documentUrl` instead of `file` to the [API](/api/cloud-api#create-a-document-robot), SDK or MCP.
- **Run on a different document**: pass `documentUrl` when starting a run. Only that run reads the new document; the stored one is kept.
- **Replace the stored document**: use **Replace Document** on the robot's edit page (from a file or a URL), or `PUT /robots/{id}/document` with `documentUrl`. Later runs use the new document.

Rules for `documentUrl`:

- `http` or `https` only, and it must point to a public address (private and internal addresses are refused).
- Up to **10 MB**, and one of the supported types (PDF, DOCX, XLSX, CSV, JPG, PNG). The file's type is checked against its content.
- Temporary errors (`429`, `5xx`, dropped connections) are retried before the request fails.
- Send either a file or `documentUrl`, not both.

## Your Own JSON Schema

:::info Maxun Cloud only
Custom JSON Schemas for document extraction are available on Maxun Cloud only.
:::

By default, Maxun infers the fields to extract from your prompt and the sample document. To fix the exact shape of the result, pass a JSON Schema as `schema` when you create a document extract robot through the [API](/api/cloud-api#create-a-document-robot), SDK routes or MCP (`maxun_extract_document`). The top level must be `type: "object"`. See [JSON Schema](/robot/agent#json-schema) for what is supported.

## Large Documents

:::info Maxun Cloud only
The context truncation notice is available on Maxun Cloud only.
:::

When a document is too long for the AI, Maxun shortens the text it sends and records a `context_truncated` [notice](/runs#notices-and-truncation) on the run, so you know some content may be missing from the result.

## Using with SDK

Document Robots are available through the <a href="/sdks">Maxun SDK</a> for programmatic usage and integration into your applications.

```javascript
// Extract specific fields
const invoiceRobot = await maxun.documents.extract('Invoice Extractor', './invoice.pdf', 'Extract invoice number, vendor name, and total amount');

// Convert a document to Markdown
const parseRobot = await maxun.documents.parse('Report Parser', './report.pdf');
```

On Maxun Cloud, the file argument can also be a public `http(s)://` URL:

```javascript
const robot = await maxun.documents.extract('Invoice', 'https://example.com/invoice.pdf', 'Total and due date');
await robot.run({ documentUrl: 'https://example.com/another-invoice.pdf' }); // this run only
await robot.replaceDocument('https://example.com/new-invoice.pdf');
```

See [Node.js Document](/sdk/node-sdk/sdk-document) and [Python Document](/sdk/python-sdk/sdk-document) for all options.

## Using with CLI

Document Robots are available through the <a href="/category/cli">Maxun CLI</a> for quick data gathering from the terminal.

```bash
# Extract specific fields from a PDF, CSV, or XLSX file
maxun robots doc-extract invoice.pdf \
  --prompt "Extract invoice number, vendor name, and total amount" \
  --name "Invoice Extractor"

# Convert a document to Markdown, HTML, links, and a summary
maxun robots doc-parse report.pdf \
  --formats "markdown,html,links,summary" \
  --name "Report Parser"

# Parse a spreadsheet
maxun robots doc-parse data.xlsx \
  --formats "markdown" \
  --name "Spreadsheet Parser"
```
