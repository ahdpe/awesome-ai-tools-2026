<div align="center">

# Awesome AI Tools 2026

**Compare AI tools by task, cost, source availability, local use and API support.**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Tools](https://img.shields.io/badge/tools-{{TOOL_COUNT}}-2ea44f)](#catalog)
[![Last updated](https://img.shields.io/badge/updated-{{LAST_UPDATED_BADGE}}-0969da)](#maintenance)
[![Stars](https://img.shields.io/github/stars/ahdpe/awesome-ai-tools-2026?style=flat&logo=github)](https://github.com/ahdpe/awesome-ai-tools-2026/stargazers)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

</div>

<p align="center">
  <strong>English</strong> · <a href="README.ru.md">Русская версия</a>
</p>

> **{{TOOL_COUNT}} tools · {{CATEGORY_COUNT}} categories** · [Browse by category](#browse-the-catalog) · [What changed](CHANGELOG.md) · [JSON](data/tools.json)

## Start here

| Task | Where to start | When to pick another tool |
|---|---|---|
| Research a question | [[Perplexity]] for a web search with citations | [[Elicit]] for academic papers or [[Gemini Notebook]] for sources you select |
| Write or revise a draft | [[ChatGPT]] for a first draft from notes | [[Claude]] for a long document or [[Gemini]] for work in Google apps |
| Change a codebase | [[Cursor]] for editing in an IDE | [[OpenAI Codex]] for parallel tasks or [[OpenCode]] for a local model |
| Run a model locally | [[LM Studio]] for a desktop interface | [[Ollama]] for scripts or [[vLLM]] to serve multiple users |
| Build a searchable archive | [[Docling]] to extract text and tables from PDFs | [[Firecrawl]] for web pages or [[whisper.cpp]] for recordings |
| Automate a workflow | [[n8n]] to connect apps visually | [[LangGraph]] for branching logic in code or [[Browser Use]] for browser steps |
| Test an AI feature | [[Promptfoo]] to compare outputs before release | [[Langfuse]] to investigate individual requests after release |
| Produce media | [[ComfyUI]] for local image workflows | [[Runway]] for video or [[ElevenLabs]] for narration |
| Connect multiple models | [[OpenRouter]] for a hosted API | [[LiteLLM]] to run your own gateway and track costs |

<details>
<summary><strong>Example project · Search meeting recordings and PDFs on your own machine</strong></summary>

1. Transcribe recordings with [[whisper.cpp]]. Keep each timestamp and file name.
2. Extract text and tables with [[Docling]]. Keep the page number with each passage.
3. Create local embeddings with [[Ollama]] and store them alongside the source references in PostgreSQL with [[pgvector]].
4. Retrieve relevant passages for each question. Ask a local model to cite the page or timestamp, then check the original.

Download the models first. Select local providers for transcription, embeddings and answers before processing private files.

</details>

## Browse the catalog

{{TOC}}

<a id="catalog"></a>

## Catalog

{{CATALOG}}

## How entries are labeled

- **Access** describes the easiest entry point, not every pricing plan. Pricing changes often; verify it on the official site.
- **Source** is `Open`, `Closed`, `Mixed`, or `Source available`. `Mixed` usually means an open client or model exists alongside proprietary hosted services.
- **Local** means a meaningful part of the tool or model can run on your own hardware. A desktop client that only calls a cloud model is not counted as local.
- **API** indicates an official API or SDK. Access may require a separate paid or business plan.

## Selection criteria

An entry should:

1. Solve a clear, practical problem.
2. Be usable or actively maintained as of the review date.
3. Link to an official product, documentation, or source repository.
4. Offer distinct value instead of duplicating a stronger entry.
5. Describe access and openness without promotional claims.

We accept no paid placement. We exclude abandoned projects, thin wrappers with no meaningful differentiation, affiliate links, undisclosed sponsored placement, and tools whose primary purpose is harmful or deceptive activity.

## Contributing

Suggestions and corrections are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. Vendors may submit their own product, but must disclose their affiliation and use the same factual format as every other entry.

The catalog is generated from [`data/tools.json`](data/tools.json). Do not edit the catalog tables by hand.

<a id="maintenance"></a>

## Maintenance

Updated on **{{LAST_UPDATED}}**. [View the changelog](CHANGELOG.md).

- Structured data and both language versions are checked in CI.
- Links are checked on pull requests and on a weekly schedule.
- Stale or discontinued tools move out of the active catalog.
- Pricing and feature labels are snapshots, not guarantees.

## License

[MIT](LICENSE). Descriptions are provided for informational purposes; product names and trademarks belong to their respective owners.
