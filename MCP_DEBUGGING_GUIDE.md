# Debug the real MCP research agent

The default in-memory transport runs `mcp_client` and `mcp_server` in one Python
process. This is the easiest mode for stepping from the agent into an MCP tool.

## 1. Install both projects

From the repository root:

```bash
uv sync --directory mcp_server
uv sync --directory mcp_client
```

## 2. Add credentials

Paste credentials into `mcp_client/.env`. In-memory mode loads both client and
server settings from that file.

Required for the interactive agent:

```dotenv
GOOGLE_API_KEY=your_key
```

Also required for the complete web-research workflow:

```dotenv
PPLX_API_KEY=your_key
FIRECRAWL_API_KEY=your_key
```

`GITHUB_TOKEN`, `OPENAI_API_KEY`, and the `OPIK_*` values are optional.

When running the server independently, add its credentials to
`mcp_server/.env` as well.

## 3. Run normally

```bash
cd mcp_client
uv run python -m src.client --transport in-memory
```

## 4. Debug in VS Code

1. Open the repository root in VS Code.
2. Install Microsoft's Python extension.
3. Open **Run and Debug**.
4. Select **Research Agent: in-memory**.
5. Add breakpoints and press **F5**.

Useful first breakpoints:

- `mcp_client/src/client.py`: `main()`
- `mcp_client/src/utils/mcp_startup_utils.py`:
  `get_capabilities_from_mcp_client()`
- `mcp_client/src/utils/handle_agent_loop_utils.py`: `handle_agent_loop()`
- `mcp_client/src/utils/handle_agent_loop_utils.py`: `execute_tool()`
- `mcp_server/src/server.py`: `create_mcp_server()`
- `mcp_server/src/routers/tools.py`: any registered MCP tool

Suggested order:

1. Step through client and in-memory server creation.
2. Watch the client discover tools, resources, and prompts.
3. Enter a user message and follow the agent loop.
4. Stop at `execute_tool()` when Gemini requests an MCP tool.
5. Continue into the matching server router and tool implementation.

Use **F10** to step over, **F11** to step into, **Shift+F11** to step out, and
**F5** to continue.
