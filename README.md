<div align="center">

# Awesome AI Tools 2026

**Compare AI tools by task, cost, source availability, local use and API support.**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Tools](https://img.shields.io/badge/tools-95-2ea44f)](#catalog)
[![Last updated](https://img.shields.io/badge/updated-2026--12--23-0969da)](#maintenance)
[![Stars](https://img.shields.io/github/stars/ahdpe/awesome-ai-tools-2026?style=flat&logo=github)](https://github.com/ahdpe/awesome-ai-tools-2026/stargazers)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

</div>

<p align="center">
  <strong>English</strong> · <a href="README.ru.md">Русская версия</a>
</p>

> **95 tools · 10 categories** · [Browse by category](#browse-the-catalog) · [What changed](CHANGELOG.md) · [JSON](data/tools.json)

## Start here

| Task | Where to start | When to pick another tool |
|---|---|---|
| Research a question | [Perplexity](https://www.perplexity.ai/) for a web search with citations | [Elicit](https://elicit.com/) for academic papers or [Gemini Notebook](https://notebook.google.com/) for sources you select |
| Write or revise a draft | [ChatGPT](https://chatgpt.com/) for a first draft from notes | [Claude](https://claude.ai/) for a long document or [Gemini](https://gemini.google.com/) for work in Google apps |
| Change a codebase | [Cursor](https://cursor.com/) for editing in an IDE | [OpenAI Codex](https://openai.com/codex/) for parallel tasks or [OpenCode](https://opencode.ai/) for a local model |
| Run a model locally | [LM Studio](https://lmstudio.ai/) for a desktop interface | [Ollama](https://ollama.com/) for scripts or [vLLM](https://vllm.ai/) to serve multiple users |
| Build a searchable archive | [Docling](https://github.com/docling-project/docling) to extract text and tables from PDFs | [Firecrawl](https://www.firecrawl.dev/) for web pages or [whisper.cpp](https://github.com/ggml-org/whisper.cpp) for recordings |
| Automate a workflow | [n8n](https://n8n.io/) to connect apps visually | [LangGraph](https://www.langchain.com/langgraph) for branching logic in code or [Browser Use](https://github.com/browser-use/browser-use) for browser steps |
| Test an AI feature | [Promptfoo](https://www.promptfoo.dev/) to compare outputs before release | [Langfuse](https://langfuse.com/) to investigate individual requests after release |
| Produce media | [ComfyUI](https://comfy.org/) for local image workflows | [Runway](https://runway.com/) for video or [ElevenLabs](https://elevenlabs.io/) for narration |
| Connect multiple models | [OpenRouter](https://openrouter.ai/) for a hosted API | [LiteLLM](https://github.com/BerriAI/litellm) to run your own gateway and track costs |

<details>
<summary><strong>Example project · Search meeting recordings and PDFs on your own machine</strong></summary>

1. Transcribe recordings with [whisper.cpp](https://github.com/ggml-org/whisper.cpp). Keep each timestamp and file name.
2. Extract text and tables with [Docling](https://github.com/docling-project/docling). Keep the page number with each passage.
3. Create local embeddings with [Ollama](https://ollama.com/) and store them alongside the source references in PostgreSQL with [pgvector](https://github.com/pgvector/pgvector).
4. Retrieve relevant passages for each question. Ask a local model to cite the page or timestamp, then check the original.

Download the models first. Select local providers for transcription, embeddings and answers before processing private files.

</details>

## Browse the catalog

- [Assistants & Research (8)](#assistants)
- [Coding Agents & Developer Tools (9)](#coding)
- [Agent Frameworks & Automation (12)](#agents)
- [Local AI & Inference (8)](#local)
- [RAG, Search & Knowledge (12)](#rag)
- [Evaluation & Observability (9)](#evaluation)
- [Image & Design (10)](#image)
- [Video & Avatars (6)](#video)
- [Voice, Audio & Music (8)](#audio)
- [Model APIs & Platforms (13)](#platforms)

<a id="catalog"></a>

## Catalog

<a id="assistants"></a>

### Assistants & Research

General-purpose assistants, answer engines, and tools for working with sources.

| Tool | Useful for | Access | Source | Local | API |
|---|---|---|---|:---:|:---:|
| **[ChatGPT](https://chatgpt.com/)** | General-purpose assistant for writing, analysis, research, files, and multimodal work. | Free tier | Closed | No | Yes |
| **[Claude](https://claude.ai/)** | Assistant for long documents, careful reasoning, writing, and collaborative work. | Free tier | Closed | No | Yes |
| **[Gemini](https://gemini.google.com/)** | Multimodal assistant integrated with Google's apps, search, and model ecosystem. | Free tier | Closed | No | Yes |
| **[Perplexity](https://www.perplexity.ai/)** | Answer engine focused on current web research with visible citations. | Free tier | Closed | No | Yes |
| **[Microsoft Copilot](https://copilot.com/)** | Consumer and workplace assistant connected to Microsoft's productivity ecosystem. | Free tier | Closed | No | No |
| **[Gemini Notebook](https://notebook.google.com/)** | Ask questions about your sources and trace answers to cited passages. Formerly NotebookLM. API for business accounts. | Free tier | Closed | No | Yes |
| **[Elicit](https://elicit.com/)** | Find research papers, screen abstracts and compare study results in a table. | Free tier | Closed | No | Yes |
| **[Mistral Vibe](https://chat.mistral.ai/)** | Mistral’s assistant for documents and apps, formerly Le Chat. Vibe Code can use a locally served model. | Free tier | Mixed | Yes | Yes |

<a id="coding"></a>

### Coding Agents & Developer Tools

Tools that understand codebases, edit files, review changes, and help ship software.

| Tool | Useful for | Access | Source | Local | API |
|---|---|---|---|:---:|:---:|
| **[GitHub Copilot](https://github.com/features/copilot)** | Coding assistance, chat, reviews, and agents integrated with GitHub and popular IDEs. | Free tier | Closed | No | Yes |
| **[Cursor](https://cursor.com/)** | AI-first code editor for repository-aware edits, chat, and agentic development. | Free tier | Closed | No | Yes |
| **[Devin Desktop](https://devin.ai/desktop)** | Run multiple coding agents, review changes and use a terminal in one IDE. Formerly Windsurf. | Free tier | Closed | No | No |
| **[Claude Code](https://code.claude.com/docs/en/overview)** | Explore repositories, edit files and run tests in the terminal, IDE, desktop app or browser. | Paid | Closed | No | Yes |
| **[OpenAI Codex](https://openai.com/codex/)** | Delegate coding tasks, review changes and run tests. The CLI also supports local models with `--oss`. | Free tier | Mixed | Yes | Yes |
| **[Google Antigravity](https://antigravity.google/)** | Delegate coding tasks to parallel agents and review their plans, edits and browser tests. | Free tier | Closed | No | Yes |
| **[Aider](https://aider.chat/)** | Edit files from the terminal with a local or hosted model and review each change in Git. | Open source | Open | Yes | No |
| **[OpenCode](https://opencode.ai/)** | Switch between hosted and local models for coding in a terminal or desktop app, or control the agent through its SDK. | Open source | Open | Yes | Yes |
| **[Cline](https://cline.bot/)** | Open-source IDE agent with file editing, terminal use, browser control, and approvals. | Open source | Open | Yes | Yes |

<a id="agents"></a>

### Agent Frameworks & Automation

SDKs and platforms for tool use, orchestration, durable workflows, and multi-agent systems.

| Tool | Useful for | Access | Source | Local | API |
|---|---|---|---|:---:|:---:|
| **[LangChain](https://www.langchain.com/)** | Model-agnostic framework and integrations for tools, retrieval, and agent applications. | Open source | Mixed | Yes | Yes |
| **[LangGraph](https://www.langchain.com/langgraph)** | Low-level runtime for durable, stateful agents with streaming and human approval. | Open source | Open | Yes | Yes |
| **[OpenAI Agents SDK](https://openai.github.io/openai-agents-python/)** | Lightweight SDK for agents, tools, handoffs, guardrails, sessions, and tracing. | Open source | Open | Yes | Yes |
| **[Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview)** | Use Claude Code tools and permissions in Python or TypeScript agents with MCP integrations. | Usage-based | Mixed | No | Yes |
| **[Google Agent Development Kit](https://adk.dev/)** | Google's open toolkit for building, evaluating, and deploying modular agents. | Open source | Open | Yes | Yes |
| **[LlamaIndex](https://www.llamaindex.ai/)** | Framework for agents and context-augmented applications built around private data. | Open source | Mixed | Yes | Yes |
| **[CrewAI](https://crewai.com/)** | Framework and platform for role-based agent crews and automated workflows. | Open source | Mixed | Yes | Yes |
| **[Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/)** | Microsoft's open SDK for agents and multi-agent workflows in Python and .NET, the successor to AutoGen and Semantic Kernel. | Open source | Open | Yes | Yes |
| **[PydanticAI](https://pydantic.dev/docs/ai/overview/)** | Typed Python agent framework with structured outputs, tools, validation, and model portability. | Open source | Open | Yes | Yes |
| **[Dify](https://dify.ai/)** | Visual platform for AI workflows, RAG applications, agents, and model operations. | Free tier | Source available | Yes | Yes |
| **[n8n](https://n8n.io/)** | Build visual workflows with triggers and AI steps. Self-host the free Community Edition or use paid hosting. | Free tier | Source available | Yes | Yes |
| **[Browser Use](https://github.com/browser-use/browser-use)** | Automate browser tasks in Python using a local or hosted browser and a model of your choice. | Open source | Mixed | Yes | Yes |

<a id="local"></a>

### Local AI & Inference

Run models privately on laptops, workstations, or your own servers.

| Tool | Useful for | Access | Source | Local | API |
|---|---|---|---|:---:|:---:|
| **[Ollama](https://ollama.com/)** | Simple local model runtime with a CLI, model library, and HTTP API. | Free | Open | Yes | Yes |
| **[LM Studio](https://lmstudio.ai/)** | Desktop app for discovering, running, and serving local language models. | Free | Mixed | Yes | Yes |
| **[llama.cpp](https://github.com/ggml-org/llama.cpp)** | Efficient C/C++ inference engine for running quantized models across many devices. | Open source | Open | Yes | Yes |
| **[vLLM](https://vllm.ai/)** | High-throughput open inference and serving engine for production language models. | Open source | Open | Yes | Yes |
| **[Open WebUI](https://openwebui.com/)** | Self-hosted chat interface for local and hosted models with tools and knowledge bases. | Free | Source available | Yes | Yes |
| **[LocalAI](https://localai.io/)** | OpenAI-compatible local inference stack for text, images, audio, and embeddings. | Open source | Open | Yes | Yes |
| **[Jan](https://www.jan.ai/)** | Open-source desktop assistant for private local models and optional cloud providers. | Open source | Open | Yes | Yes |
| **[MLX](https://github.com/ml-explore/mlx)** | Apple Silicon array framework for efficient local machine learning research and inference. | Open source | Open | Yes | Yes |

<a id="rag"></a>

### RAG, Search & Knowledge

Retrieval, vector search, web extraction, and document preparation for AI applications.

| Tool | Useful for | Access | Source | Local | API |
|---|---|---|---|:---:|:---:|
| **[Qdrant](https://qdrant.tech/)** | Vector database and similarity search engine for retrieval-heavy AI applications. | Free tier | Mixed | Yes | Yes |
| **[Weaviate](https://weaviate.io/)** | Open vector database with hybrid search, multimodal retrieval, and managed hosting. | Free tier | Mixed | Yes | Yes |
| **[Milvus](https://github.com/milvus-io/milvus)** | Distributed open-source vector database designed for large-scale similarity search. | Open source | Open | Yes | Yes |
| **[Chroma](https://www.trychroma.com/)** | Developer-friendly retrieval database for embeddings, documents, and AI application memory. | Free tier | Mixed | Yes | Yes |
| **[pgvector](https://github.com/pgvector/pgvector)** | PostgreSQL extension for vector similarity search alongside relational application data. | Open source | Open | Yes | No |
| **[Pinecone](https://www.pinecone.io/)** | Managed vector database for semantic search, recommendations, and production retrieval. | Free tier | Closed | No | Yes |
| **[Firecrawl](https://www.firecrawl.dev/)** | Web crawling and extraction that turns sites into LLM-ready structured content. | Free tier | Mixed | Yes | Yes |
| **[Exa](https://exa.ai/)** | Web search API built for AI applications, with semantic search, page contents, and research endpoints. | Free tier | Closed | No | Yes |
| **[Tavily](https://www.tavily.com/)** | Search the web, retrieve page content and crawl sites from an agent through one API. | Free tier | Closed | No | Yes |
| **[Unstructured](https://unstructured.io/)** | Document ingestion and partitioning for PDFs, office files, email, and enterprise data. | Free tier | Mixed | Yes | Yes |
| **[Docling](https://github.com/docling-project/docling)** | Convert PDFs and scans to Markdown or JSON locally, preserving tables and reading order. | Open source | Open | Yes | Yes |
| **[Screenpipe](https://github.com/screenpipe/screenpipe)** | Search recorded screen activity and audio via a local API. Cloud integrations can send data off device. | Mixed | Source available | Yes | Yes |

<a id="evaluation"></a>

### Evaluation & Observability

Trace, test, evaluate, and monitor LLM applications and agents.

| Tool | Useful for | Access | Source | Local | API |
|---|---|---|---|:---:|:---:|
| **[LangSmith](https://www.langchain.com/langsmith/observability)** | Trace agent calls and compare test runs across frameworks. Self-hosting requires an enterprise agreement. | Free tier | Closed | Yes | Yes |
| **[Braintrust](https://www.braintrust.dev/)** | Evaluation, prompt experimentation, and production tracing platform for AI products. | Free tier | Closed | No | Yes |
| **[Langfuse](https://langfuse.com/)** | Open-source LLM observability, prompt management, evaluation, and usage analytics. | Free tier | Mixed | Yes | Yes |
| **[Arize Phoenix](https://arize.com/docs/phoenix)** | Inspect agent traces and score retrieval results on a self-hosted server under the Elastic License 2.0. | Free | Source available | Yes | Yes |
| **[W&B Weave](https://wandb.ai/site/weave/)** | Weights & Biases (now part of CoreWeave) toolkit for tracing, evaluating, and iterating on AI applications. | Free tier | Mixed | Yes | Yes |
| **[MLflow](https://mlflow.org/)** | Open platform for experiment tracking, model management, evaluation, and generative AI observability. | Open source | Open | Yes | Yes |
| **[DeepEval](https://deepeval.com/)** | Open-source testing and evaluation framework for LLM outputs, RAG, and agents. | Open source | Mixed | Yes | Yes |
| **[Ragas](https://www.ragas.io/)** | Evaluation framework focused on retrieval pipelines and context-grounded AI applications. | Open source | Mixed | Yes | Yes |
| **[Promptfoo](https://www.promptfoo.dev/)** | Open-source CLI for prompt tests, model comparisons, red teaming, and CI checks. | Open source | Open | Yes | Yes |

<a id="image"></a>

### Image & Design

Image generation, editing, design assistance, and visual workflows.

| Tool | Useful for | Access | Source | Local | API |
|---|---|---|---|:---:|:---:|
| **[Midjourney](https://www.midjourney.com/)** | High-quality image generation with strong artistic direction and style exploration. | Paid | Closed | No | No |
| **[Adobe Firefly](https://firefly.adobe.com/)** | Generative image and design tools integrated across Adobe creative applications. | Free tier | Closed | No | Yes |
| **[Gemini Image (Nano Banana)](https://aistudio.google.com/docs/image-generation)** | Google's Gemini image models for generation and conversational editing in the Gemini app and API. | Free tier | Closed | No | Yes |
| **[GPT Image](https://developers.openai.com/api/docs/guides/image-generation)** | OpenAI image generation and editing models available in ChatGPT and the OpenAI API. | Free tier | Closed | No | Yes |
| **[Canva AI](https://www.canva.com/ai/)** | Accessible AI design suite for presentations, social graphics, images, and brand assets. | Free tier | Closed | No | No |
| **[Ideogram](https://ideogram.ai/)** | Image generation particularly useful for typography, posters, logos, and graphic layouts. | Free tier | Closed | No | Yes |
| **[Leonardo.Ai](https://leonardo.ai/)** | Creative production platform for images, assets, editing, and consistent visual styles. | Free tier | Closed | No | Yes |
| **[FLUX](https://bfl.ai/)** | Generate and edit images through Black Forest Labs APIs or run selected FLUX models locally. | Mixed | Mixed | Yes | Yes |
| **[ComfyUI](https://comfy.org/)** | Node-based open workflow system for local image and generative media models. | Open source | Open | Yes | Yes |
| **[Invoke](https://github.com/invoke-ai/InvokeAI)** | Generate and refine images locally with layers, masks and reusable node workflows. | Open source | Open | Yes | Yes |

<a id="video"></a>

### Video & Avatars

Text-to-video, video editing, synthetic presenters, and production tools.

| Tool | Useful for | Access | Source | Local | API |
|---|---|---|---|:---:|:---:|
| **[Runway](https://runway.com/)** | Generative video platform with creation, transformation, editing, and production controls. | Free tier | Closed | No | Yes |
| **[Google Veo](https://deepmind.google/models/veo/)** | Google's video generation model family for cinematic clips and controllable audio-visual output. | Paid | Closed | No | Yes |
| **[Luma Dream Machine](https://lumalabs.ai/dream-machine)** | Image and video generation focused on motion, cinematic control, and fast iteration. | Free tier | Closed | No | Yes |
| **[Kling AI](https://kling.ai/)** | Text-to-video and image-to-video generation with consumer-friendly creative controls. | Free tier | Closed | No | Yes |
| **[HeyGen](https://www.heygen.com/)** | AI avatars, voice translation, and presenter videos for business communication. | Free tier | Closed | No | Yes |
| **[Synthesia](https://www.synthesia.io/)** | Enterprise avatar videos for training, onboarding, localization, and internal communication. | Free tier | Closed | No | Yes |

<a id="audio"></a>

### Voice, Audio & Music

Speech synthesis, transcription, voice agents, editing, and music generation.

| Tool | Useful for | Access | Source | Local | API |
|---|---|---|---|:---:|:---:|
| **[ElevenLabs](https://elevenlabs.io/)** | Speech synthesis, voice cloning, dubbing, transcription, and conversational voice agents. | Free tier | Closed | No | Yes |
| **[Descript](https://www.descript.com/)** | Text-based editing for podcasts and video with transcription and voice tools. | Free tier | Closed | No | Yes |
| **[Suno](https://suno.com/)** | Song generation from prompts with vocals, lyrics, arrangement, and style controls. | Free tier | Closed | No | No |
| **[Deepgram](https://deepgram.com/)** | Low-latency speech-to-text, text-to-speech, and voice agent APIs. | Free tier | Closed | No | Yes |
| **[AssemblyAI](https://www.assemblyai.com/)** | Speech-to-text and audio intelligence APIs for transcription, streaming, and speech understanding. | Free tier | Closed | No | Yes |
| **[Cartesia](https://www.cartesia.ai/)** | Real-time voice generation infrastructure for responsive conversational applications. | Free tier | Closed | No | Yes |
| **[OpenAI Whisper](https://github.com/openai/whisper)** | Open-source multilingual speech recognition and translation model for local transcription. | Open source | Open | Yes | Yes |
| **[whisper.cpp](https://github.com/ggml-org/whisper.cpp)** | Transcribe recordings offline on a CPU or GPU with a command-line tool or an embedded C API. | Open source | Open | Yes | Yes |

<a id="platforms"></a>

### Model APIs & Platforms

Hosted model access, inference APIs, routing, and developer platforms.

| Tool | Useful for | Access | Source | Local | API |
|---|---|---|---|:---:|:---:|
| **[OpenAI API](https://developers.openai.com/api/docs)** | Developer platform for text, reasoning, multimodal, realtime, image, audio, and agent APIs. | Usage-based | Closed | No | Yes |
| **[Anthropic API](https://platform.claude.com/docs/en/api/overview)** | Claude model API with tool use, prompt caching, batches, and enterprise controls. | Usage-based | Closed | No | Yes |
| **[Google AI Studio](https://aistudio.google.com/)** | Browser workspace and API access for prototyping with Google's Gemini models. | Free tier | Closed | No | Yes |
| **[Google Cloud Gemini platform](https://cloud.google.com/gemini/platform)** | Google Cloud service for deploying models and agents with enterprise controls, formerly Vertex AI. | Usage-based | Closed | No | Yes |
| **[Amazon Bedrock](https://aws.amazon.com/bedrock/)** | AWS service for accessing foundation models from many providers with agents, guardrails, and knowledge bases. | Usage-based | Closed | No | Yes |
| **[Mistral Studio](https://docs.mistral.ai/studio/)** | Mistral's developer console and API (formerly La Plateforme) for models, agents, evaluations, and usage monitoring. | Usage-based | Mixed | No | Yes |
| **[DeepSeek API](https://api-docs.deepseek.com/)** | Integrate DeepSeek models into chat applications and switch between thinking and non-thinking modes. | Usage-based | Mixed | No | Yes |
| **[GroqCloud](https://console.groq.com/)** | Low-latency hosted inference for supported open and commercial models. | Free tier | Closed | No | Yes |
| **[Together AI](https://www.together.ai/)** | Cloud platform for open-model inference, fine-tuning, dedicated endpoints, and GPU workloads. | Usage-based | Closed | No | Yes |
| **[Fireworks AI](https://fireworks.ai/)** | Fast model inference, fine-tuning, and production deployment for generative applications. | Usage-based | Closed | No | Yes |
| **[OpenRouter](https://openrouter.ai/)** | Unified API and routing layer for models from many different providers. | Mixed | Closed | No | Yes |
| **[LiteLLM](https://github.com/BerriAI/litellm)** | Route requests across model providers, track costs and set fallback models through a self-hosted gateway. | Open source | Mixed | Yes | Yes |
| **[Hugging Face Inference Providers](https://huggingface.co/docs/inference-providers/index)** | Unified access to hosted models and inference providers through the Hugging Face ecosystem. | Free tier | Mixed | No | Yes |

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

Updated on **December 23, 2026**. [View the changelog](CHANGELOG.md).

- Structured data and both language versions are checked in CI.
- Links are checked on pull requests and on a weekly schedule.
- Stale or discontinued tools move out of the active catalog.
- Pricing and feature labels are snapshots, not guarantees.

## License

[MIT](LICENSE). Descriptions are provided for informational purposes; product names and trademarks belong to their respective owners.
