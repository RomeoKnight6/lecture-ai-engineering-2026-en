# Lecture 06 answers

## Exercises


- Tool name in STEP 1 — glossary_search_glossary
- STEP 2 [tool call] — glossary_search_glossary({'query': 'homework levels'})
- STEP 3 [tool call] — fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 [tool call] — aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview', 'topics': ['general']})
- Observations and questions — The tool count grew as I added servers: 3 (glossary) → 4 (+ fetch) → 9 (+ aws). In STEP 3 the agent chose `fetch_fetch` on its own and passed the URL from my question. Each tool name is the server name plus the tool name, which is why the AWS tool is `aws_aws___search_documentation`. The fetch tool's description, written by its author, tells the model "this tool now grants you internet access", so I should check a server's provider and description before adding it.

## Homework


- Level attempted (Basic / Implementation / Advanced) — Advanced (Implementation also done, see the end)
- What you did for Advanced — I chose VS Code, read its official MCP configuration documentation, and compared it with `app/mcp_servers.json`.
- Results — VS Code compared with `app/mcp_servers.json`:

| Question | VS Code | `app/mcp_servers.json` |
|---|---|---|
| Where does the configuration go? | Project: `.mcp.json` in the workspace root. All projects: `~/.copilot/mcp-config.json`. Or use the Command Palette: **MCP: Add Server** | `app/mcp_servers.json` in the repository, read by my agent |
| Start a server with a command | `"type": "stdio"`, `"command"`, `"args"` | `"command"`, `"args"` (no `type`) |
| Connect to a server by URL | `"type": "http"`, `"url"` | `"url"` (no `type`) |
| Where does it apply? | `.mcp.json`: that project only. `~/.copilot/mcp-config.json`: all projects | This project's agent only |

Other differences: VS Code also supports `tools` (which server tools to allow), `env`, `cwd` and `headers`, and uses `${NAME}` for secrets. The top-level key `mcpServers` is the same in both. The older `.vscode/mcp.json` format (key `servers`) is deprecated.

- Date checked — 29 November 2026
- Official documentation —
  - https://code.visualstudio.com/docs/agents/reference/mcp-configuration
  - https://code.visualstudio.com/docs/agent-customization/mcp-servers
- Observations and questions — VS Code now uses the same `mcpServers` key as my file, so my entries mostly need a `type` added. I did not run these configurations in VS Code; the comparison comes from the documentation only.

### Also done: Implementation

- What you did for Implementation — Published `make_quiz` on the MCP server in `app/mcp_server.py` (it appears as `glossary_make_quiz`) and asked for a quiz on a lecture that does not exist.
- Results — `uv run python -m app.mcp_agent --trace "Make a quiz for Lecture 99."` gave:
  - `[tool call]   glossary_make_quiz({'lecture': 99})`
  - `[tool error]  glossary_make_quiz -> Error executing tool make_quiz: Lecture 99 has no glossary terms. Available lectures: 1, 2, 3, 5`
  - The model said Lecture 99 does not exist, listed Lectures 1, 2, 3 and 5, and asked which one I wanted.
- Observations and questions — The message came back on a `[tool error]` line, so my tool raises an error instead of returning a message. The model still used the text to recover.

### Also done: Basic

- What you did for Basic — Exposed `get_lecture_summary` on the glossary MCP server in `app/mcp_server.py` and kept the agent as provided.
- Results — `glossary_get_lecture_summary` appears in the tool list. `uv run python -m app.mcp_agent --trace "What will we learn in Lecture 02?"` gave:
  - `[tool call]   glossary_get_lecture_summary({'lecture': 2})`
  - `[tool return] glossary_get_lecture_summary -> # Lecture 02 Fine-Tuning and LoRA ...`
  - The answer summarised Lecture 02 (Fine-Tuning and LoRA) and ended with "Lecture 2". The usage line shows 2 model responses.
- Observations and questions — The agent discovers the new tool when it starts, so I did not change the agent or `app/mcp_servers.json`. The model picked the tool and the argument (`lecture: 2`) from the tool's description and my question ("Lecture 02" became the integer 2).
