# MCP Server Onboarding Guide

> **Purpose:** A reference document to learn the `mcp_server` codebase from first principles through deep implementation details. Read top-to-bottom on your first pass, then use the index to jump back to specific topics.

---

## Table of Contents

1. [Start Here: What Problem Does This Solve?](#1-start-here-what-problem-does-this-solve)
2. [MCP Basics (If You're New)](#2-mcp-basics-if-youre-new)
3. [How This Project Fits In](#3-how-this-project-fits-in)
4. [Architecture at a Glance](#4-architecture-at-a-glance)
5. [Directory Map](#5-directory-map)
6. [The Request Lifecycle (End-to-End)](#6-the-request-lifecycle-end-to-end)
7. [Layer 1: Entry Point — `server.py`](#7-layer-1-entry-point--serverpy)
8. [Layer 2: Routers — MCP Registration](#8-layer-2-routers--mcp-registration)
9. [Layer 3: Tools — Thin Orchestration](#9-layer-3-tools--thin-orchestration)
10. [Layer 4: App Handlers — Core Logic](#10-layer-4-app-handlers--core-logic)
11. [Layer 5: Config, Models, and Utils](#11-layer-5-config-models-and-utils)
12. [The Research Workflow (Business Logic)](#12-the-research-workflow-business-logic)
13. [File & Folder Conventions on Disk](#13-file--folder-conventions-on-disk)
14. [All 11 Tools — Quick Reference](#14-all-11-tools--quick-reference)
15. [LLM Integration Deep Dive](#15-llm-integration-deep-dive)
16. [Transport Modes: stdio vs HTTP vs In-Memory](#16-transport-modes-stdio-vs-http-vs-in-memory)
17. [Monitoring with Opik](#17-monitoring-with-opik)
18. [Suggested Learning Path](#18-suggested-learning-path)
19. [Reflection Questions (Self-Check)](#19-reflection-questions-self-check)
20. [Glossary](#20-glossary)

---

## 1. Start Here: What Problem Does This Solve?

You have an **AI agent** (in `mcp_client/`) that needs to perform **research tasks**:
- Read article guidelines
- Scrape websites, GitHub repos, YouTube videos
- Run web searches via Perplexity
- Filter and curate sources
- Compile everything into a final `research.md`

Instead of hard-coding all that logic inside the agent, this project **exposes each capability as an MCP tool**. The agent discovers tools at runtime and calls them — like a plugin system for AI.

**Mental model:**

```
User → MCP Client (agent brain) → MCP Server (research toolbox) → External APIs
                                         ↓
                                   Files on disk (.nova/, research.md)
```

The server does **not** decide the full workflow on its own. It exposes atomic tools + one big **prompt** (`full_research_instructions_prompt`) that tells the agent *how* to chain those tools. The intelligence of *when* to call what lives mostly in the client LLM.

---

## 2. MCP Basics (If You're New)

### What is MCP?

**Model Context Protocol (MCP)** is an open standard for connecting AI applications to external capabilities. Think of it as **USB-C for AI tools** — one protocol, many clients and servers.

### Three MCP Primitives

| Primitive | Analogy | In this project |
|-----------|---------|-----------------|
| **Tools** | Functions the AI can call | `extract_guidelines_urls`, `run_perplexity_research`, etc. |
| **Resources** | Read-only data the AI can fetch | `system://status`, `system://memory` |
| **Prompts** | Pre-built instruction templates | `full_research_instructions_prompt` |

### How a tool call works

1. Client asks server: "What tools do you have?" → `list_tools`
2. LLM decides: "I need `extract_guidelines_urls` with `research_directory=/path/to/folder`"
3. Client sends `call_tool` to server
4. Server runs the Python function, returns JSON result
5. LLM reads the result and decides the next step

### What is FastMCP?

This project uses **[FastMCP](https://github.com/jlowin/fastmcp)** — a Python framework that turns decorated functions into MCP endpoints with minimal boilerplate:

```python
@mcp.tool()
async def my_tool(arg: str) -> dict:
    return {"status": "success"}
```

FastMCP handles JSON schema generation, transport, and protocol compliance.

---

## 3. How This Project Fits In

The repo has two sibling projects:

| Project | Role |
|---------|------|
| `mcp_server/` | **This codebase** — exposes research tools via MCP |
| `mcp_client/` | Terminal agent that connects to the server and orchestrates the workflow |

You can also connect **other MCP clients** (Cursor, Claude Desktop, Zed) to this server — see the root `README.md` section 8.

**Key insight:** `create_mcp_server()` in `server.py` is imported by the client for **in-memory** mode (server runs inside the client process). For **stdio** or **HTTP**, the server runs as a separate process.

---

## 4. Architecture at a Glance

```
┌─────────────────────────────────────────────────────────────────┐
│                        src/server.py                            │
│  create_mcp_server() → FastMCP instance                         │
└───────────────────────────┬─────────────────────────────────────┘
                            │ registers
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
┌───────────────┐  ┌───────────────┐  ┌───────────────────┐
│ routers/      │  │ routers/      │  │ routers/          │
│ tools.py      │  │ resources.py  │  │ prompts.py        │
│ @mcp.tool()   │  │ @mcp.resource │  │ @mcp.prompt()     │
└───────┬───────┘  └───────┬───────┘  └─────────┬─────────┘
        │ delegates        │ delegates          │ delegates
        ▼                  ▼                    ▼
┌───────────────┐  ┌───────────────┐  ┌───────────────────┐
│ tools/*.py    │  │ resources/*.py│  │ prompts/*.py      │
│ (orchestrate) │  │ (read data)   │  │ (return strings)  │
└───────┬───────┘  └───────────────┘  └───────────────────┘
        │ calls
        ▼
┌───────────────────────────────────────────────────────────────┐
│ app/*.py — handlers (scraping, Perplexity, GitHub, YouTube…)  │
└───────────────────────────┬───────────────────────────────────┘
                            │ uses
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
┌───────────────┐  ┌───────────────┐  ┌───────────────────┐
│ config/       │  │ models/       │  │ utils/            │
│ settings,     │  │ Pydantic      │  │ llm, files,       │
│ constants,    │  │ schemas       │  │ markdown, opik    │
│ prompts       │  │               │  │                   │
└───────────────┘  └───────────────┘  └───────────────────┘
                            │
                            ▼
              External: Firecrawl, Perplexity, Gemini, GitIngest
```

### Design pattern: Thin routers, fat handlers

- **Routers** (`routers/`) — MCP-facing layer. Decorators, docstrings (shown to the LLM), Opik tracking.
- **Tools** (`tools/`) — Glue between router and business logic. Validates paths, reads/writes files, shapes return dicts.
- **App handlers** (`app/`) — Reusable domain logic (scraping, LLM calls). Not MCP-aware.
- **Utils** — Cross-cutting helpers (LLM factory, file I/O, markdown building).

**Why this split?** You can test `app/scraping_handler.py` without spinning up an MCP server. You can swap MCP frameworks without rewriting scraping logic.

---

## 5. Directory Map

```
mcp_server/
├── pyproject.toml          # Dependencies, Python 3.12.11, entry point
├── .env                    # API keys (not committed)
├── .env.example            # Template for required env vars
├── .mcp.json.sample        # Sample config for Cursor/Claude Desktop
└── src/
    ├── server.py           # ★ START HERE — bootstraps FastMCP
    ├── config/
    │   ├── settings.py     # Pydantic settings from .env
    │   ├── constants.py    # File/folder name constants
    │   └── prompts.py      # LLM prompt templates (long strings)
    ├── routers/
    │   ├── tools.py        # Registers all 11 @mcp.tool handlers
    │   ├── resources.py    # Registers system resources
    │   └── prompts.py      # Registers workflow prompt
    ├── tools/              # One file per MCP tool (orchestration)
    ├── app/                # Domain logic handlers
    ├── prompts/            # Prompt content implementations
    ├── resources/          # Resource data fetchers
    ├── models/             # Pydantic data models
    └── utils/              # Shared utilities
```

---

## 6. The Request Lifecycle (End-to-End)

Example: Agent calls `scrape_and_clean_other_urls(research_directory="/data/my_article")`

```
1. MCP Client sends JSON-RPC over stdio/HTTP/in-memory
       ↓
2. FastMCP routes to the async wrapper in routers/tools.py
       ↓
3. opik_context.update_thread_id()  (if monitoring enabled)
       ↓
4. scrape_and_clean_other_urls_tool(research_directory, concurrency_limit)
   in tools/scrape_and_clean_other_urls_tool.py:
       - validate_research_folder()
       - read guidelines_filenames.json → get "other_urls" list
       - read article_guideline.md for cleaning context
       - call app/scraping_handler.scrape_urls_concurrently()
       - write .md files to .nova/urls_from_guidelines/
       - return { status, counts, message, ... }
       ↓
5. FastMCP serializes dict → JSON → back to client
       ↓
6. Agent LLM reads message, picks next tool
```

Every tool follows this same skeleton: **validate → read inputs → call handler → write outputs → return structured dict**.

---

## 7. Layer 1: Entry Point — `server.py`

**File:** `src/server.py`

### What it does

1. Configures logging (`configure_logging()`)
2. Sets `GIT_TERMINAL_PROMPT=0` so git never blocks waiting for credentials
3. Exposes `create_mcp_server()` — builds and registers everything
4. When run directly (`python -m src.server`), starts the server with a transport

### Key function

```python
def create_mcp_server() -> FastMCP:
    mcp = FastMCP(name=settings.server_name, version=settings.version)
    register_mcp_tools(mcp)
    register_mcp_resources(mcp)
    register_mcp_prompts(mcp)
    return mcp
```

### CLI options

| Flag | Default | Meaning |
|------|---------|---------|
| `--transport stdio` | — | Speak MCP over stdin/stdout (for Cursor, Claude Desktop) |
| `--transport streamable-http` | **default** | HTTP server on port 8001 |
| `--port 8001` | 8001 | HTTP port |

### Run commands

```bash
cd mcp_server
uv sync                                          # install deps
uv run python -m src.server                      # HTTP on :8001
uv run python -m src.server --transport stdio    # stdio mode
uv run mcp-server --transport stdio              # same via pyproject script alias
```

---

## 8. Layer 2: Routers — MCP Registration

### `routers/tools.py`

This is the **public API surface** the LLM sees. Each tool:

1. Has an `@mcp.tool()` decorator (FastMCP registers it + generates JSON schema from type hints + docstring)
2. Has `@opik.track(type="tool")` for observability
3. Is `async` (even if underlying logic is sync — FastMCP expects async handlers)
4. Delegates to a `*_tool()` function in `tools/`

**Important:** The **docstring** in the router becomes the tool description shown to the LLM. Keep it accurate — the agent relies on it to know arguments and return shape.

Tool names exposed to MCP are derived from function names:
- `extract_guidelines_urls` (Python) → same name in MCP
- `scrape_and_clean_other_urls` → same

### `routers/resources.py`

Resources are **URI-addressed read-only data**:

| URI | Purpose |
|-----|---------|
| `system://status` | Platform, Python version, cwd, safe env vars |
| `system://memory` | Server memory usage (via psutil) |

### `routers/prompts.py`

Registers `full_research_instructions_prompt` — a large string describing the 6-step research workflow. The client loads it with `/prompt/full_research_instructions_prompt`.

---

## 9. Layer 3: Tools — Thin Orchestration

Each file in `tools/` implements one MCP tool's **orchestration logic**.

### Typical tool structure (pattern to recognize)

Using `extract_guidelines_urls_tool.py` as the canonical example:

```python
def extract_guidelines_urls_tool(research_folder: str) -> Dict[str, Any]:
    # 1. Path setup
    research_path = Path(research_folder)
    nova_path = research_path / NOVA_FOLDER

    # 2. Validation
    validate_research_folder(research_path)
    validate_guidelines_file(guidelines_path)

    # 3. Ensure output dirs exist
    nova_path.mkdir(parents=True, exist_ok=True)

    # 4. Read input file(s)
    text = guidelines_path.read_text(encoding="utf-8")

    # 5. Call app/ handler for domain work
    all_urls = extract_urls(text)
    local_file_paths = extract_local_paths(text)

    # 6. Write output artifact(s)
    output_path.write_text(json.dumps(data, indent=2))

    # 7. Return structured dict (always includes status + message)
    return {"status": "success", ..., "message": "Human-readable summary"}
```

### Sync vs async tools

| Sync (`def`) | Async (`async def`) |
|--------------|---------------------|
| `extract_guidelines_urls_tool` | `scrape_and_clean_other_urls_tool` |
| `process_local_files_tool` | `process_github_urls_tool` |
| `create_research_file_tool` | `run_perplexity_research_tool` |
| | Most network/LLM-heavy tools |

Async tools use `asyncio.gather` for concurrency (scraping, Perplexity queries).

---

## 10. Layer 4: App Handlers — Core Logic

These modules are **MCP-agnostic** — pure Python domain logic.

| Handler | Responsibility | Key external deps |
|---------|----------------|-------------------|
| `guideline_extractions_handler.py` | Regex URL + local path extraction | — |
| `scraping_handler.py` | Firecrawl scrape + Gemini markdown cleanup | Firecrawl, LangChain/Gemini |
| `github_handler.py` | Clone/analyze repos via gitingest | gitingest, git |
| `youtube_handler.py` | Transcribe videos via Gemini | google-genai |
| `perplexity_handler.py` | Web search, parse/append results | LangChain/Perplexity |
| `generate_queries_handler.py` | LLM query generation with structured output | LangChain/Gemini |
| `source_selection_handler.py` | LLM source filtering & top-N selection | LangChain/Gemini |
| `notebook_handler.py` | Jupyter notebook processing (if referenced) | nbformat |

### Scraping pipeline (`scraping_handler.py`) — worth studying

```
URL → Firecrawl.scrape() → raw markdown
                              ↓
                    Gemini cleans/filters (PROMPT_CLEAN_MARKDOWN)
                              ↓
                    convert_markdown_images_to_urls()
                              ↓
                    saved as .md file
```

Concurrency is controlled by `asyncio.Semaphore(concurrency_limit)` — default 4 parallel scrapes.

### Perplexity pipeline (`perplexity_handler.py`)

```
query → get_chat_model("perplexity", PerplexityResponse)
      → structured output: List[SourceAnswer]
      → append to perplexity_results.md with global source IDs
```

Source IDs are monotonic across research rounds (`compute_next_source_id` scans existing file).

---

## 11. Layer 5: Config, Models, and Utils

### `config/settings.py`

Central configuration via **Pydantic Settings** — loads from `.env` automatically.

Notable fields:
- **Model assignments:** `youtube_transcription_model`, `scraping_model`, `query_generation_model`, `source_selection_model`
- **API keys:** `GOOGLE_API_KEY`, `PPLX_API_KEY`, `FIRECRAWL_API_KEY`, etc. (stored as `SecretStr`)
- **`llm_configs` property:** Maps model nicknames → LangChain identifiers + params

Access globally: `from ..config.settings import settings`

### `config/constants.py`

Single source of truth for filenames and folder names. **Always use these constants** instead of hardcoding strings — the workflow prompt references the same names.

### `config/prompts.py`

Long template strings with `{placeholders}`. Used by handlers when calling LLMs. Not MCP prompts — these are **internal LLM system/user prompts**.

### `models/query_models.py`

Pydantic models for **structured LLM output**:
- `GeneratedQueries` — list of `{question, reason}`
- `SourceSelection` — `{selection_type, source_ids}`
- `TopSourceSelection` — `{selected_urls, reasoning}`

Used with `get_chat_model(model_id, Schema)` → `model.with_structured_output(schema)`.

### `utils/llm_utils.py`

**Single factory for all LLM calls:**

```python
chat_model = get_chat_model(settings.query_generation_model, GeneratedQueries)
response = await chat_model.ainvoke(prompt)
```

Handles API key lookup, Opik wrapping, structured output.

### `utils/file_utils.py`

Validation helpers + directory markdown collectors used when assembling `research.md`.

### `utils/markdown_utils.py`

Builds collapsible HTML `<details>` sections for the final research file.

---

## 12. The Research Workflow (Business Logic)

This is the **intended tool sequence** (defined in `prompts/research_instructions_prompt.py`):

```
Step 1: SETUP
  └─ extract_guidelines_urls
       reads article_guideline.md → writes .nova/guidelines_filenames.json

Step 2: PROCESS GUIDELINE SOURCES (can run in parallel)
  ├─ process_local_files
  ├─ scrape_and_clean_other_urls
  ├─ process_github_urls
  └─ transcribe_youtube_urls

Step 3: RESEARCH LOOP × 3 rounds
  ├─ generate_next_queries → .nova/next_queries.md
  └─ run_perplexity_research → appends .nova/perplexity_results.md

Step 4: FILTER
  └─ select_research_sources_to_keep
       → .nova/perplexity_sources_selected.md
       → .nova/perplexity_results_selected.md

Step 5: DEEP SCRAPE
  ├─ select_research_sources_to_scrape → .nova/urls_to_scrape_from_research.md
  └─ scrape_research_urls → .nova/urls_from_research/*.md

Step 6: COMPILE
  └─ create_research_file → research.md (at research folder root)
```

**Failure policy (from the prompt):** If a tool processes **zero items successfully**, the agent must halt and ask the user — not silently continue.

---

## 13. File & Folder Conventions on Disk

Given a research folder like `data/my_article/`:

```
my_article/
├── article_guideline.md              # INPUT — your research brief
├── research.md                       # OUTPUT — final compilation
└── .nova/                            # Hidden working directory
    ├── guidelines_filenames.json       # Extracted URLs + local paths
    ├── local_files_from_research/      # Copied local files
    ├── urls_from_guidelines/           # Scraped web URLs from guidelines
    ├── urls_from_guidelines_code/      # GitHub repo summaries
    ├── urls_from_guidelines_youtube_videos/  # YouTube transcripts
    ├── next_queries.md                 # Generated search queries
    ├── perplexity_results.md           # All Perplexity results (append-only)
    ├── perplexity_sources_selected.md  # Comma-separated source IDs
    ├── perplexity_results_selected.md  # Filtered Perplexity blocks
    ├── urls_to_scrape_from_research.md # URLs chosen for full scrape
    └── urls_from_research/             # Full scraped research sources
```

**Data flows forward:** each step reads artifacts from previous steps. If you run tools out of order, you'll get validation errors or empty results.

---

## 14. All 11 Tools — Quick Reference

| # | MCP Tool Name | Input | Primary Output | Handler(s) |
|---|---------------|-------|----------------|------------|
| 1 | `extract_guidelines_urls` | `research_directory` | `guidelines_filenames.json` | `guideline_extractions_handler` |
| 2 | `process_local_files` | `research_directory` | `local_files_from_research/` | file copy logic in tool |
| 3 | `scrape_and_clean_other_urls` | `research_directory`, `concurrency_limit?` | `urls_from_guidelines/` | `scraping_handler` |
| 4 | `process_github_urls` | `research_directory` | `urls_from_guidelines_code/` | `github_handler` |
| 5 | `transcribe_youtube_urls` | `research_directory` | `urls_from_guidelines_youtube_videos/` | `youtube_handler` |
| 6 | `generate_next_queries` | `research_directory`, `n_queries?` | `next_queries.md` | `generate_queries_handler` |
| 7 | `run_perplexity_research` | `research_directory`, `queries[]` | appends `perplexity_results.md` | `perplexity_handler` |
| 8 | `select_research_sources_to_keep` | `research_directory` | selected files | `source_selection_handler` |
| 9 | `select_research_sources_to_scrape` | `research_directory`, `max_sources?` | `urls_to_scrape_from_research.md` | `source_selection_handler` |
| 10 | `scrape_research_urls` | `research_directory`, `concurrency_limit?` | `urls_from_research/` | `scraping_handler` |
| 11 | `create_research_file` | `research_directory` | `research.md` | `perplexity_handler` + `markdown_utils` |

All tools return a dict with at least `"status"` and `"message"`.

---

## 15. LLM Integration Deep Dive

### Which model for what?

| Task | Setting key | Default model |
|------|-------------|---------------|
| YouTube transcription | `youtube_transcription_model` | `gemini-3.5-flash` |
| Markdown cleaning after scrape | `scraping_model` | `gemini-3.5-flash` |
| Query generation | `query_generation_model` | `gemini-2.5-pro` |
| Source selection | `source_selection_model` | `gemini-3.5-flash` |
| Perplexity web search | hardcoded `"perplexity"` | `sonar-pro` |

### Structured output pattern

Instead of parsing free-form LLM text, handlers define Pydantic schemas:

```python
# 1. Define schema in models/query_models.py
class GeneratedQueries(BaseModel):
    queries: List[QueryAndReason]

# 2. Get model with schema binding
llm = get_chat_model(settings.query_generation_model, GeneratedQueries)

# 3. Invoke — response is already typed
response = await llm.ainvoke(prompt)
# response.queries[0].question  ← guaranteed structure
```

This reduces brittle regex parsing (though Perplexity results on disk still use markdown with regex parsers).

### Required API keys by feature

| Feature | Required key |
|---------|--------------|
| Scraping | `FIRECRAWL_API_KEY` |
| Scraping cleanup, queries, selection, YouTube | `GOOGLE_API_KEY` |
| Perplexity research | `PPLX_API_KEY` |
| Private GitHub repos | `GITHUB_TOKEN` (optional for public) |
| Opik tracing | `OPIK_API_KEY`, `OPIK_WORKSPACE` |

---

## 16. Transport Modes: stdio vs HTTP vs In-Memory

| Mode | How it runs | When to use |
|------|-------------|-------------|
| **In-memory** | Client imports `create_mcp_server()` directly | Local dev, debugging — fastest iteration |
| **stdio** | Separate process, JSON-RPC over stdin/stdout | Cursor, Claude Desktop, production isolation |
| **streamable-http** | HTTP server (default port 8001) | Remote clients, web integrations |

```
In-memory:  mcp_client ──imports──► create_mcp_server()  (same Python process)

stdio:      mcp_client ◄──stdin/stdout──► mcp_server process

HTTP:       mcp_client ──HTTP──► mcp_server :8001
```

---

## 17. Monitoring with Opik

[Opik](https://www.comet.com/site/products/opik/) (by Comet) traces tool calls and LLM invocations.

### Where it's wired

- `@opik.track()` on every router tool/resource/prompt
- `TrackedLangChainModel` wrapper injects `OpikTracer` into LangChain callbacks
- `track_genai_client()` wraps Gemini client for YouTube transcription
- `opik_context` maintains a per-session `thread_id`

### Enable/disable

Set `OPIK_API_KEY` + `OPIK_PROJECT_NAME` in `.env`. If missing, everything runs normally without tracing (`is_opik_enabled()` returns False).

---

## 18. Suggested Learning Path

Work through these in order. **Do not skip reading the files** — open each one in your editor as you go.

### Phase 1 — Orientation (30 min)

- [ ] Read this guide sections 1–6
- [ ] Skim root `README.md` sections 5–8
- [ ] Run `uv sync` in `mcp_server/`
- [ ] Open `src/server.py` and trace `create_mcp_server()` calls

### Phase 2 — Follow one tool end-to-end (45 min)

Pick **`extract_guidelines_urls`** (simplest — no async, no external API):

1. `routers/tools.py` → find `extract_guidelines_urls`
2. `tools/extract_guidelines_urls_tool.py` → full orchestration
3. `app/guideline_extractions_handler.py` → regex logic
4. `config/constants.py` → filename constants used

**Exercise:** Create a test folder with a minimal `article_guideline.md` containing one URL and one quoted `"example.py"`. Trace what `guidelines_filenames.json` would contain.

### Phase 3 — Understand async + external APIs (1 hr)

Study **`scrape_and_clean_other_urls`**:

1. Tool file → how it reads `guidelines_filenames.json`
2. `app/scraping_handler.py` → Firecrawl + Gemini pipeline
3. `config/prompts.py` → `PROMPT_CLEAN_MARKDOWN`
4. `utils/llm_utils.py` → model factory

**Exercise:** What happens if Firecrawl succeeds but the LLM clean step times out? (Read `clean_markdown` — it falls back to raw content.)

### Phase 4 — Research loop (1 hr)

1. `prompts/research_instructions_prompt.py` — full workflow spec
2. `tools/generate_next_queries_tool.py` + `app/generate_queries_handler.py`
3. `tools/run_perplexity_research_tool.py` + `app/perplexity_handler.py`
4. `tools/select_research_sources_to_keep_tool.py` + `app/source_selection_handler.py`

**Exercise:** Draw a diagram of how source IDs flow from Perplexity → selection → final `research.md`.

### Phase 5 — Compilation + extension (45 min)

1. `tools/create_research_file_tool.py`
2. `utils/markdown_utils.py`
3. Pick one tool you want to add and sketch where each layer would live

### Phase 6 — Run it live

```bash
# Terminal 1 — from repo root, use the client (in-memory mode)
cd mcp_client && uv run python -m src.client

# At prompt:
/prompt/full_research_instructions_prompt
# Then provide your research folder path
```

Watch server logs to see tool calls in real time.

---

## 19. Reflection Questions (Self-Check)

Use these to verify understanding without peeking at code:

1. **What are the three MCP primitives, and which files register each one?**
2. **Why are routers thin and `app/` handlers fat? What would break if you put Firecrawl calls directly in `routers/tools.py`?**
3. **Why does the server set `GIT_TERMINAL_PROMPT=0`?**
4. **What file must exist before `scrape_and_clean_other_urls` can run? What creates it?**
5. **Why does `run_perplexity_research` take a `queries` list instead of reading `next_queries.md` itself?**
6. **What's the difference between `perplexity_results.md` and `perplexity_results_selected.md`?**
7. **Why use Pydantic structured output for query generation but markdown files for Perplexity results?**
8. **How would you add a 12th tool? List the files you'd create or modify.**
9. **What transport would you use to connect Cursor to this server?**
10. **If Opik is disabled, does the server behavior change functionally?**

<details>
<summary>Answer hints (expand after trying yourself)</summary>

1. Tools → `routers/tools.py`, Resources → `routers/resources.py`, Prompts → `routers/prompts.py`
2. Testability, separation of concerns, reusability outside MCP
3. MCP has no interactive terminal; git credential prompts would hang forever
4. `.nova/guidelines_filenames.json`, created by `extract_guidelines_urls`
5. Separation of concerns — agent/LLM chooses which queries to run; tool stays stateless regarding query selection
6. Full raw results vs LLM-filtered quality subset
7. Structured output for machine parsing at generation time; markdown for human-readable append-only research log
8. `app/new_handler.py`, `tools/new_tool.py`, add import + `@mcp.tool` in `routers/tools.py`, update `tools/__init__.py`
9. stdio with `uv run python -m src.server --transport stdio`
10. No functional change — only observability/tracing is lost

</details>

---

## 20. Glossary

| Term | Meaning |
|------|---------|
| **MCP** | Model Context Protocol — standard for AI ↔ tool communication |
| **FastMCP** | Python framework used to build this server |
| **Tool** | Callable function exposed to the AI agent |
| **Resource** | Read-only URI-addressed data |
| **Prompt (MCP)** | Pre-built instruction template the client can load |
| **Transport** | How client and server communicate (stdio, HTTP, in-memory) |
| **Research directory** | Folder containing `article_guideline.md` — passed to every tool |
| **NOVA folder** | Hidden `.nova/` subfolder for intermediate artifacts |
| **Structured output** | LLM response constrained to a Pydantic schema |
| **Handler** | Domain logic in `app/` — not MCP-aware |
| **Opik** | Optional tracing/monitoring for tool and LLM calls |

---

## Quick File Index (Jump Reference)

| I want to understand… | Open this file |
|----------------------|----------------|
| Server startup | `src/server.py` |
| Tool registration | `src/routers/tools.py` |
| Env vars & models | `src/config/settings.py` |
| Filename constants | `src/config/constants.py` |
| LLM prompt templates | `src/config/prompts.py` |
| Full workflow instructions | `src/prompts/research_instructions_prompt.py` |
| LLM factory | `src/utils/llm_utils.py` |
| Web scraping | `src/app/scraping_handler.py` |
| Perplexity search | `src/app/perplexity_handler.py` |
| Source filtering | `src/app/source_selection_handler.py` |
| Final report assembly | `src/tools/create_research_file_tool.py` |
| Pydantic LLM schemas | `src/models/query_models.py` |

---

*Last updated from codebase exploration. Re-read `server.py` and `routers/tools.py` after any major refactor — they are the map to everything else.*
