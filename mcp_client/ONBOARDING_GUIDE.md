# MCP Client Onboarding Guide

> **Purpose:** A reference document to learn the `mcp_client` codebase from first principles through deep implementation details. Read top-to-bottom on your first pass, then use the index to jump back to specific topics.
>
> **Companion doc:** See `mcp_server/ONBOARDING_GUIDE.md` for the toolbox this client orchestrates.

---

## Table of Contents

1. [Start Here: What Problem Does This Solve?](#1-start-here-what-problem-does-this-solve)
2. [Client vs Server — Who Does What?](#2-client-vs-server--who-does-what)
3. [Architecture at a Glance](#3-architecture-at-a-glance)
4. [Directory Map](#4-directory-map)
5. [The Conversation Lifecycle (End-to-End)](#5-the-conversation-lifecycle-end-to-end)
6. [Layer 1: Entry Point — `client.py`](#6-layer-1-entry-point--clientpy)
7. [Layer 2: Input Parsing & Routing](#7-layer-2-input-parsing--routing)
8. [Layer 3: The Agent Loop (ReAct)](#8-layer-3-the-agent-loop-react)
9. [Layer 4: LLM Integration (Gemini)](#9-layer-4-llm-integration-gemini)
10. [Layer 5: MCP Connection & Transport](#10-layer-5-mcp-connection--transport)
11. [Terminal Commands Reference](#11-terminal-commands-reference)
12. [Configuration & Environment](#12-configuration--environment)
13. [Conversation History — How Memory Works](#13-conversation-history--how-memory-works)
14. [Monitoring with Opik](#14-monitoring-with-opik)
15. [Suggested Learning Path](#15-suggested-learning-path)
16. [Reflection Questions (Self-Check)](#16-reflection-questions-self-check)
17. [Practical: Run Your First Research Workflow](#17-practical-run-your-first-research-workflow)
18. [Glossary](#18-glossary)

---

## 1. Start Here: What Problem Does This Solve?

The **MCP server** exposes research tools (scrape, search, compile). But something still needs to:

- Talk to you in the terminal
- Decide **which tool to call next**
- Chain tools into a multi-step workflow
- Remember what happened earlier in the session

That "something" is the **MCP client** — the **agent brain**.

**Mental model:**

```
You (terminal)
    ↓ type message or /command
MCP Client
    ├── Gemini LLM (decides: reply or call a tool?)
    ├── Conversation history (memory)
    └── FastMCP Client (talks to server)
            ↓ call_tool("scrape_research_urls", {...})
        MCP Server (research toolbox)
            ↓
        Files on disk + external APIs
```

The client is intentionally **thin on business logic**. It does not scrape websites or run Perplexity itself. It **orchestrates** the server tools using an LLM in a ReAct-style loop.

---

## 2. Client vs Server — Who Does What?

| Responsibility | MCP Client (`mcp_client/`) | MCP Server (`mcp_server/`) |
|----------------|---------------------------|------------------------------|
| User interface | ✅ Terminal REPL (`👤 You:`) | ❌ |
| Workflow decisions | ✅ LLM picks tools & order | ❌ (only exposes atomic tools) |
| Tool execution | ❌ (delegates via MCP) | ✅ Firecrawl, Perplexity, etc. |
| Workflow instructions | Loads MCP **prompt** | Defines `full_research_instructions_prompt` |
| LLM for orchestration | ✅ Gemini (`google.genai`) | ❌ |
| LLM inside tools | ❌ | ✅ LangChain + Gemini/Perplexity |
| File artifacts | ❌ | ✅ Writes `.nova/`, `research.md` |

**Key insight:** The full 6-step research workflow lives as a **prompt** on the server, but the **client LLM** reads it and decides when to call each tool. The server never auto-runs the whole pipeline.

---

## 3. Architecture at a Glance

```
┌─────────────────────────────────────────────────────────────────┐
│                        src/client.py                            │
│  main() → connect MCP → REPL loop                               │
└───────────────────────────┬─────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
┌───────────────┐  ┌───────────────┐  ┌───────────────────┐
│ parse_message │  │ handle_message│  │ mcp_startup_utils │
│ _utils.py     │  │ _utils.py     │  │ (list tools etc.) │
│ classify input│  │ route by type │  │                   │
└───────────────┘  └───────┬───────┘  └───────────────────┘
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
     ┌────────────┐ ┌───────────┐ ┌──────────────┐
     │ command_   │ │ handle_   │ │ (normal msg  │
     │ utils.py   │ │ agent_    │ │  → agent     │
     │ /tools etc │ │ loop_     │ │    loop)     │
     └────────────┘ │ utils.py  │ └──────────────┘
                    └─────┬─────┘
                          │
              ┌───────────┼───────────┐
              ▼                       ▼
     ┌────────────────┐     ┌─────────────────┐
     │ llm_utils.py   │     │ FastMCP Client  │
     │ Gemini + tools │     │ call_tool()     │
     └────────────────┘     └────────┬────────┘
                                     ▼
                              MCP Server process
```

### Design pattern: Parse → Route → Act

1. **Parse** — classify input (`NORMAL_MESSAGE`, `/tools`, `/prompt/...`, etc.)
2. **Route** — `handle_user_message` picks the right handler
3. **Act** — either print info, load a prompt, or run the agent loop

The **agent loop** (`handle_agent_loop_utils.py`) is the heart of the system — a manual ReAct cycle.

---

## 4. Directory Map

```
mcp_client/
├── pyproject.toml          # Dependencies, Python 3.12.11
├── .env                    # API keys (not committed)
├── .env.example            # Template
└── src/
    ├── client.py           # ★ START HERE — main REPL
    ├── settings.py         # Pydantic config (model, paths, keys)
    └── utils/
        ├── types.py                    # InputType enum, ProcessedInput
        ├── parse_message_utils.py      # Classify user input
        ├── handle_message_utils.py     # Route to handlers
        ├── handle_agent_loop_utils.py  # ★ ReAct loop + tool execution
        ├── command_utils.py            # /tools, /prompt, /resource handlers
        ├── llm_utils.py                # Gemini config + response parsing
        ├── mcp_startup_utils.py        # Startup banner
        ├── print_utils.py              # Colored terminal output
        ├── logging_utils.py            # Log level setup
        └── opik_handler.py             # Optional tracing
```

**Note:** The client is smaller than the server (~13 Python files). Most complexity lives in two files: `handle_agent_loop_utils.py` and `llm_utils.py`.

---

## 5. The Conversation Lifecycle (End-to-End)

Example: You type a natural-language message after loading the research prompt.

```
1. client.py: input("👤 You: ")  →  "Run the workflow for /path/to/data/..."
       ↓
2. parse_message_utils.py: InputType.NORMAL_MESSAGE
       ↓
3. handle_message_utils.py:
       - Append message to conversation_history (Gemini Content format)
       - Call handle_agent_loop()
       ↓
4. handle_agent_loop_utils.py (loop):
       a. build_llm_config_with_tools() — attach all MCP tools as Gemini function declarations
       b. LLMClient.generate_content(conversation_history)
       c. If LLM returns function_call → execute_tool via MCP → append result → loop again
       d. If LLM returns text only → print response → break
       ↓
5. FastMCP: client.call_tool("extract_guidelines_urls", {research_directory: "..."})
       ↓
6. MCP Server runs tool, returns JSON
       ↓
7. Client appends: "Tool 'extract_guidelines_urls' executed successfully. Result: {...}"
       ↓
8. Loop continues — LLM sees result, picks next tool...
       ↓
9. Eventually LLM responds with text (no tool call) → loop exits → back to 👤 You:
```

This is classic **ReAct** (Reason + Act): the LLM reasons, acts (tool call), observes the result, repeats.

---

## 6. Layer 1: Entry Point — `client.py`

**File:** `src/client.py`

### What it does on startup

1. Parses CLI args (`--transport`)
2. Configures Opik (optional)
3. Creates FastMCP `Client` (in-memory or stdio)
4. Lists tools, resources, prompts from server
5. Prints startup banner
6. Enters infinite REPL loop

### Transport initialization

**In-memory (default):**

```python
project_root = Path(__file__).parent.parent.parent  # repo root
sys.path.insert(0, str(project_root))
from mcp_server.src.server import create_mcp_server

mcp_server = create_mcp_server()
mcp_client = Client(mcp_server)
```

The server runs **inside the same Python process**. Fastest for development.

**Stdio:**

```python
config = {
    "mcpServers": {
        "research-agent": {
            "transport": "stdio",
            "command": "uv",
            "args": ["--directory", str(settings.server_main_path), "run", "-m", "src.server", "--transport", "stdio"],
        }
    }
}
mcp_client = Client(config)
```

Spawns `mcp_server` as a **child process** communicating over stdin/stdout.

### Run commands

```bash
cd mcp_client
uv sync
uv run python -m src.client                    # in-memory (default)
uv run python -m src.client --transport stdio  # separate server process
```

### State maintained across turns

| Variable | Purpose |
|----------|---------|
| `conversation_history` | List of `types.Content` — full chat + tool results |
| `thinking_enabled` | Show/hide Gemini "thought" summaries (default: on) |
| `tools`, `resources`, `prompts` | Cached from server at startup (not refreshed) |

---

## 7. Layer 2: Input Parsing & Routing

### `parse_message_utils.py` — classify only, no side effects

Maps raw strings to `ProcessedInput` with an `InputType`:

| User types | InputType |
|------------|-----------|
| Normal text | `NORMAL_MESSAGE` |
| `/tools` | `COMMAND_INFO_TOOLS` |
| `/resources` | `COMMAND_INFO_RESOURCES` |
| `/prompts` | `COMMAND_INFO_PROMPTS` |
| `/prompt/full_research_instructions_prompt` | `COMMAND_PROMPT` |
| `/resource/system://status` | `COMMAND_RESOURCE` |
| `/model-thinking-switch` | `COMMAND_MODEL_THINKING_SWITCH` |
| `/quit` | `TERMINATE` |
| Unknown `/foo` | `COMMAND_UNKNOWN` |

### `handle_message_utils.py` — dispatch table

```python
if parsed_input.input_type == InputType.NORMAL_MESSAGE:
    conversation_history.append(user_message)
    await handle_agent_loop(...)

elif parsed_input.input_type == InputType.COMMAND_PROMPT:
    prompt_content = await handle_prompt_command(...)
    conversation_history.append(prompt_content)
    await handle_agent_loop(...)   # LLM immediately starts working on prompt
```

**Important:** Loading a prompt (`/prompt/...`) both adds it to history **and** triggers the agent loop — the LLM starts executing immediately.

### `command_utils.py` — slash commands

| Command | Behavior |
|---------|----------|
| `/tools`, `/resources`, `/prompts` | Print formatted list (no LLM call) |
| `/prompt/<name>` | Fetch prompt from server via `client.get_prompt()` |
| `/resource/<uri>` | Fetch resource via `client.read_resource()`, print to terminal |
| `/model-thinking-switch` | Toggle `thinking_enabled` |

---

## 8. Layer 3: The Agent Loop (ReAct)

**File:** `src/utils/handle_agent_loop_utils.py`

This is the most important file in the client.

### The loop (simplified)

```python
while True:
    response = await llm_client.generate_content(conversation_history)

    if function_call:
        tool_result = await client.call_tool(name, args)
        conversation_history.append(user_message_with_tool_result)
        # continue loop
    else:
        print(final_text)
        conversation_history.append(assistant_response)
        break  # done — return to user prompt
```

### Key design decisions

**1. Automatic function calling is DISABLED**

In `llm_utils.py`:

```python
automatic_function_calling=types.AutomaticFunctionCallingConfig(disable=True)
```

Gemini will *suggest* function calls, but **the client executes them manually** via MCP. This gives full control over logging, error handling, and which transport runs the tool.

**2. Tool results are appended as user messages**

After a tool runs:

```python
tool_response = f"Tool '{name}' executed successfully. Result: {tool_result}"
conversation_history.append(types.Content(role="user", parts=[types.Part(text=tool_response)]))
```

Not the native Gemini `function_response` format — plain text pretending to be a user turn. Simple and works, but worth knowing if you debug conversation history.

**3. One tool call per LLM turn**

`extract_first_function_call` only takes the **first** function call. The LLM is expected to call one tool at a time (though the workflow prompt tells it some steps can run in parallel — Gemini may still batch calls; only the first is executed per turn).

**4. Unknown function calls are rejected**

If the LLM calls a function name not in the MCP tools list, an error is appended to history.

### `execute_tool()` — the MCP bridge

```python
tool_result = await client.call_tool(name, args)
```

This is the single line connecting the LLM's decision to the server's implementation. Everything else is plumbing.

---

## 9. Layer 4: LLM Integration (Gemini)

**File:** `src/utils/llm_utils.py`

### Orchestrator model

The client uses **Google Gemini directly** (`google.genai`), not LangChain — despite LangChain being in `pyproject.toml` (likely shared deps with server or reserved for future use).

Default model: `gemini-3.5-flash` (from `settings.model_id`)

### MCP tools → Gemini function declarations

At the start of each agent loop:

```python
for tool in mcp_tools:
    types.FunctionDeclaration(
        name=tool.name,
        description=tool.description,
        parameters=tool.inputSchema,   # JSON Schema from MCP server
    )
```

The server's tool docstrings (in `routers/tools.py`) become the descriptions Gemini reads when deciding what to call.

### Thinking mode

Gemini 3.x supports extended "thinking" (chain-of-thought before answering).

| Setting | Source | Default |
|---------|--------|---------|
| `thinking_level` | `settings.thinking_level` | `"low"` |
| `include_thoughts` | Toggled by `/model-thinking-switch` | `True` |

When enabled, thoughts print in magenta before tool calls or final answers:

```
🤔 LLM's Thoughts:
I'll start by extracting URLs from the guidelines...
```

### Response parsing helpers

| Function | Extracts |
|----------|----------|
| `extract_thought_summary()` | Parts marked `thought=True` |
| `extract_final_answer()` | Text parts that are not thoughts |
| `extract_first_function_call()` | First `function_call` name + args |

### Supported models

`LLMClient` currently **only supports Gemini** (`model_id.startswith("gemini")`). Other models in `orchestrator_configs` (e.g. `gpt-4.1`) are defined but not wired up in `LLMClient`.

---

## 10. Layer 5: MCP Connection & Transport

### FastMCP Client

The client uses `fastmcp.Client` — same library family as the server.

```python
async with mcp_client:
    while True:
        ...
        await mcp_client.call_tool(name, args)
```

The `async with` context manager handles connection lifecycle.

### Transport comparison (client perspective)

| Mode | Flag | Server location | Pros | Cons |
|------|------|-----------------|------|------|
| **In-memory** | default | Same process | Fast, easy debugging, breakpoints in server code | Shared memory, less isolation |
| **Stdio** | `--transport stdio` | Child process via `uv run` | Process isolation, closer to production | Slower startup, harder to debug across processes |

**Path resolution:** `settings.server_main_path` defaults to `../mcp_server` relative to the client project.

### Startup capability discovery

```python
tools = await client.list_tools()
resources = await client.list_resources()
prompts = await client.list_prompts()
```

Cached once at startup — if you add tools to the server mid-session, restart the client to see them.

---

## 11. Terminal Commands Reference

After startup you see:

```
🛠️  Available tools: 11
📚 Available resources: 2
💬 Available prompts: 1

Available Commands: /tools, /resources, /prompts, /prompt/<name>, /resource/<uri>, /model-thinking-switch, /quit

👤 You:
```

| Command | What it does |
|---------|--------------|
| `/tools` | List all MCP tools with descriptions |
| `/resources` | List resources (`system://status`, `system://memory`) |
| `/prompts` | List available prompts |
| `/prompt/full_research_instructions_prompt` | Load workflow instructions → triggers agent |
| `/resource/system://status` | Print server system info |
| `/model-thinking-switch` | Toggle thought display |
| `/quit` | Exit |
| *(anything else)* | Sent to Gemini as a normal message |

---

## 12. Configuration & Environment

**File:** `src/settings.py`

### Key settings

| Field | Env var | Default | Purpose |
|-------|---------|---------|---------|
| `model_id` | — | `gemini-3.5-flash` | Orchestrator LLM |
| `thinking_level` | — | `"low"` | Gemini 3.x reasoning depth |
| `server_main_path` | — | `../mcp_server` | Path for stdio spawn |
| `google_api_key` | `GOOGLE_API_KEY` | — | **Required** for orchestrator |
| `log_level` | `LOG_LEVEL` | `INFO` | Client logging |

### Required `.env` for the client

Minimum to run:

```bash
GOOGLE_API_KEY=your-key-here    # Orchestrator (client)
```

For a **full research workflow**, the **server** also needs keys — put these in **both** `mcp_client/.env` and `mcp_server/.env` (or export in shell):

```bash
GOOGLE_API_KEY=...
PPLX_API_KEY=...
FIRECRAWL_API_KEY=...
GITHUB_TOKEN=...          # optional, for private repos
```

Copy template: `cp .env.example .env`

### Client vs server API key usage

| Key | Used by client? | Used by server? |
|-----|-----------------|-----------------|
| `GOOGLE_API_KEY` | ✅ Orchestrator LLM | ✅ Tool LLMs (scrape clean, queries, YouTube) |
| `PPLX_API_KEY` | ❌ | ✅ Perplexity research |
| `FIRECRAWL_API_KEY` | ❌ | ✅ Web scraping |

In **in-memory mode**, both run in one process — one `.env` in `mcp_client/` may suffice if the server's settings also load from env (they do via pydantic-settings).

---

## 13. Conversation History — How Memory Works

`conversation_history` is a `List[types.Content]` passed to Gemini on every agent loop turn.

### What gets stored

| Event | Added as |
|-------|----------|
| User types message | `role="user"` |
| `/prompt/...` loaded | `role="user"` (prompt text) |
| Tool executes | `role="user"` (fake: "Tool 'X' executed successfully. Result: ...") |
| LLM final answer | `role="model"` (assistant content from response) |

### What is NOT stored separately

- Tool call metadata (name/args) — only the text result
- Thought summaries — displayed but not always persisted as distinct turns

### Session scope

History lasts for the **entire client session**. It is **not** saved to disk. Restarting the client clears memory.

### Implications for long workflows

A full research run may involve **many** tool calls across **dozens** of LLM turns. The history grows large. If you hit context limits, you may need to restart or start a fresh session for a new research folder.

---

## 14. Monitoring with Opik

Optional tracing for Gemini calls on the client side.

**Enable:** Set `OPIK_API_KEY`, `OPIK_WORKSPACE`, `OPIK_PROJECT_NAME` in `.env`.

**Where wired:**
- `configure_opik()` at startup
- `track_genai_client()` wraps the Gemini client in `LLMClient`

The **server** has separate Opik tracking for tool executions. Together they give end-to-end traces when both are configured.

---

## 15. Suggested Learning Path

### Phase 1 — Orientation (20 min)

- [ ] Read this guide sections 1–5
- [ ] Open `src/client.py` — trace `main()` from startup to REPL
- [ ] Run the client: `cd mcp_client && uv run python -m src.client`
- [ ] Try `/tools` and `/prompts` (no LLM cost)

### Phase 2 — Follow the agent loop (45 min)

1. `handle_message_utils.py` — see routing for `NORMAL_MESSAGE`
2. `handle_agent_loop_utils.py` — read the full `while True` loop
3. `llm_utils.py` — see how MCP tools become Gemini functions
4. Set a breakpoint on `execute_tool()` and send a simple message that triggers one tool

**Exercise:** After reading the loop, explain in your own words why `automatic_function_calling` is disabled.

### Phase 3 — Commands & prompts (30 min)

1. `parse_message_utils.py` — all input types
2. `command_utils.py` — `/prompt/` handler
3. Load `/prompt/full_research_instructions_prompt` and watch the agent start (don't need to finish)

**Exercise:** What's the difference between `/resource/system://status` and a normal message asking "what's the system status?"?

### Phase 4 — Transport modes (20 min)

1. Run in-memory vs stdio and compare startup logs
2. Find `settings.server_main_path` — verify it points to your `mcp_server/`

### Phase 5 — Connect to server guide (ongoing)

When a tool runs, switch to the server onboarding guide and trace the same tool name on the server side. Client + server docs together = full picture.

---

## 16. Reflection Questions (Self-Check)

1. **What is the client's job vs the server's job?**
2. **What happens when you type `/prompt/full_research_instructions_prompt`?** List each step in code order.
3. **Why are tool results appended as `role="user"` messages?** What alternative exists?
4. **Where do tool names and descriptions seen by Gemini come from?**
5. **What does `automatic_function_calling=disable` change in behavior?**
6. **Why is in-memory transport the default for development?**
7. **If the LLM calls `scrape_urls` (wrong name), what happens?**
8. **Which API keys does the client need vs the server for a full research run?**
9. **What state persists between `👤 You:` prompts?**
10. **Where would you change the default orchestrator model?**

<details>
<summary>Answer hints (expand after trying yourself)</summary>

1. Client orchestrates (LLM + REPL); server executes research tools
2. parse → COMMAND_PROMPT → get_prompt from server → append to history → handle_agent_loop → LLM starts calling tools
3. Simpler history format; alternative is Gemini native function_response parts
4. MCP server's `@mcp.tool()` docstrings and schemas, fetched at startup via list_tools
5. Client manually executes tools via MCP instead of Gemini auto-running them
6. Same process, easier debugging, no subprocess spawn
7. Error appended to history: "Unknown function call: 'scrape_urls'"
8. Client: GOOGLE_API_KEY; Server also: PPLX, FIRECRAWL, optionally GITHUB
9. conversation_history, thinking_enabled; tools list is static from startup
10. `settings.py` → `model_id` (must be a Gemini model for current LLMClient)

</details>

---

## 17. Practical: Run Your First Research Workflow

This section bridges onboarding → doing real work. Follow step by step.

### Prerequisites checklist

```bash
# From repo root
cd mcp_client && uv sync
cd ../mcp_server && uv sync

# Ensure .env exists in BOTH projects (or export vars)
cp .env.example .env   # in each folder, then fill in keys
```

Required keys for full workflow: `GOOGLE_API_KEY`, `PPLX_API_KEY`, `FIRECRAWL_API_KEY`

### Pick a research folder

Available sample guidelines in this repo:

| Folder | Topic |
|--------|-------|
| `data/research_function_calling/` | Function calling lesson (has existing `research.md` you can compare against) |
| `data/sample_research_folder/` | Sample research topic |
| `data/sample_context_engineering/` | Context engineering |
| `data/sample_workflows_vs_agents/` | Workflows vs agents |

Get the absolute path:

```bash
cd data/research_function_calling && pwd
# Example output: /Users/you/Research-Agent/data/research_function_calling
```

### Start the client

```bash
cd mcp_client
uv run python -m src.client
```

### Step-by-step session

**Step 1 — Load the workflow prompt**

```
👤 You: /prompt/full_research_instructions_prompt
```

The agent should explain the numbered workflow steps and ask for your research directory.

**Step 2 — Provide the research folder**

```
👤 You: The research folder is /absolute/path/to/data/research_function_calling. Run the complete workflow from start to finish.
```

Replace with your actual `pwd` output.

**Step 3 — Watch the agent work**

You'll see:

```
🤔 LLM's Thoughts:        (if thinking enabled)
🔧 Function Call (Tool):
  Tool: extract_guidelines_urls
  Arguments: { "research_directory": "..." }
⚡ Executing tool 'extract_guidelines_urls' via MCP server...
✅ Tool execution successful!
```

This repeats for each tool until the workflow completes.

**Step 4 — Verify output**

When done, check:

```bash
ls data/research_function_calling/
# Should include: research.md, .nova/

ls data/research_function_calling/.nova/
# guidelines_filenames.json, perplexity_results.md, urls_from_research/, etc.
```

Open `research.md` in your editor — that's the compiled research artifact.

### Tips for a smooth first run

| Tip | Why |
|-----|-----|
| Use **in-memory** mode first | Easier to debug if something fails |
| Start with `research_function_calling` | Smaller guideline, existing output to compare |
| Don't interrupt mid-tool | Scraping/Perplexity can take minutes |
| Watch for "0/N succeeded" | Workflow prompt says agent must halt on total failure |
| Toggle thinking off if noisy | `/model-thinking-switch` |
| Check server logs | Set `LOG_LEVEL=DEBUG` in `.env` for detail |

### Shorter practice run (single tool)

To test without the full workflow:

```
👤 You: Call extract_guidelines_urls for research directory /absolute/path/to/data/research_function_calling and tell me what it found.
```

One tool, one turn (maybe two). Good for verifying setup before a 30+ minute full run.

### Troubleshooting

| Problem | Fix |
|---------|-----|
| `GOOGLE_API_KEY environment variable not set` | Add key to `mcp_client/.env` |
| Perplexity/Firecrawl 401 | Add keys to `mcp_server/.env` (or shared env) |
| `Research folder does not exist` | Use absolute path, check spelling |
| Client hangs on GitHub URL | Private repo without `GITHUB_TOKEN` |
| Unknown command | Commands are case-sensitive paths for `/resource/`, lowercase for others |

### What to explore after your first run

1. Compare `.nova/` artifacts against the file tree in `mcp_server/ONBOARDING_GUIDE.md` section 13
2. Re-read one tool result in the terminal and find the same logic in `mcp_server/src/tools/`
3. Try stdio mode: `uv run python -m src.client --transport stdio`
4. Run a **different** `data/` folder for a second topic

---

## 18. Glossary

| Term | Meaning |
|------|---------|
| **Orchestrator** | The client-side Gemini model that decides tool calls |
| **ReAct loop** | Reason → Act (tool) → Observe → repeat |
| **REPL** | Read-Eval-Print Loop — the `👤 You:` terminal interface |
| **In-memory transport** | Server imported directly, no subprocess |
| **Stdio transport** | Server spawned as child process |
| **Function declaration** | Gemini's view of an MCP tool (name, description, schema) |
| **Conversation history** | In-session memory passed to Gemini each turn |
| **Thinking mode** | Gemini extended reasoning, shown in magenta |
| **ProcessedInput** | Parsed user input with type metadata |
| **Agent loop** | `handle_agent_loop()` — runs until LLM gives final text |

---

## Quick File Index (Jump Reference)

| I want to understand… | Open this file |
|----------------------|----------------|
| App startup & REPL | `src/client.py` |
| Config & model choice | `src/settings.py` |
| Input classification | `src/utils/parse_message_utils.py` |
| Message routing | `src/utils/handle_message_utils.py` |
| **ReAct / tool loop** | `src/utils/handle_agent_loop_utils.py` |
| Gemini + tool binding | `src/utils/llm_utils.py` |
| Slash commands | `src/utils/command_utils.py` |
| Input type enum | `src/utils/types.py` |
| Server-side tools (companion) | `mcp_server/ONBOARDING_GUIDE.md` |
| Full workflow definition | `mcp_server/src/prompts/research_instructions_prompt.py` |

---

*Read `handle_agent_loop_utils.py` after `client.py` — that loop is the core of everything the client does.*
