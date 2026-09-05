# NIGHTFALL // Local Agent

NIGHTFALL is a local-first coding agent for Visual Studio Code. It connects to any OpenAI-compatible HTTP server—including local `llama.cpp` deployments—and provides an interactive chat-based interface for exploring, modifying, and debugging code.

The extension is designed to keep project data local and gives users explicit control over file, terminal, and external-tool permissions.

## Key capabilities

- Chat with a coding agent directly inside VS Code
- Connect to local or remote OpenAI-compatible APIs
- Support for `llama.cpp` and other compatible servers
- Read, search, list, edit, and inspect workspace files
- Run terminal commands when approved
- Review Git diffs
- Attach files to the current session
- Load workspace and global Markdown skills
- Connect to local or remote MCP servers
- Automatically compact long contexts
- Persist and restore recent sessions
- Save durable project facts to `.nightfall/project-memory.md`
- Create and restore file-edit snapshots
- Detect repeated tool calls and stop potential doom loops

## Architecture

The repository is organized into several main layers:

- `src/extension.ts` — VS Code extension entry point and command registration
- `src/agent/` — Agent loop, sessions, context management, compaction, and project memory
- `src/llm/` — OpenAI-compatible HTTP client and message types
- `src/tools/` — Workspace tools such as file access, search, terminal execution, Git diffs, and snapshots
- `src/permissions/` — Approval and access-control logic
- `src/mcp/` — MCP server connection and tool discovery
- `src/ui/` — Chat panel and user-interface behavior
- `test/` — Unit tests for the agent, tools, memory, compaction, and registries

The agent follows a tool-using loop:

1. Build context from the workspace, session, attached files, skills, MCP servers, and project memory.
2. Send the request to the configured OpenAI-compatible model.
3. Execute requested tools after permission checks.
4. Append tool results to the session.
5. Continue until the model returns an answer, the user stops the session, or the iteration limit is reached.

## Getting started

Install dependencies and compile the extension:

```bash
npm install
npm run compile
```

Open the repository in VS Code, press `F5`, and launch the Extension Development Host. Then run:

```text
Local Agent: Open Chat
```

The extension requires an OpenAI-compatible server. The default configuration expects a local server at:

```text
http://127.0.0.1:8082/v1
```

For `llama.cpp`, a typical server command is:

```bash
./llama-server \
  -m /path/to/model.gguf \
  --host 127.0.0.1 \
  --port 8082
```

## Default model configuration

The default settings are:

- Endpoint: `http://127.0.0.1:8082/v1`
- API key: `local`
- Model: `LFM2.5-2.6B-Q4_K_M`
- Temperature: `0.2`
- Maximum iterations: `30`
- Context window: `32,768` tokens
- Automatic compaction: `80%` of the configured context window

These values can be changed through VS Code settings under `localAgent`.

## Agent modes

The chat panel supports the following modes:

- `ask` — Answer questions without modifying files or running commands
- `code` — Implement requested changes
- `debug` — Reproduce, isolate, fix, and verify issues
- `explore` — Search the codebase and report findings without making changes
- `general` — Perform broader multi-step tasks
- `plan` — Create or edit Markdown plans under `docs/` or `.agents/`

## Permissions and safety

Reads are approved automatically by default. The following operations require approval unless explicitly enabled:

- Existing-file edits
- File operations
- Terminal commands
- MCP and external-tool calls
- Access to paths outside the workspace

Relevant settings include:

```text
localAgent.autoApproveReads
localAgent.autoApproveWrites
localAgent.autoApproveTerminal
localAgent.autoApproveTools
localAgent.autoApproveFileOperations
localAgent.externalDirectoryAccess
```

The agent also includes:

- A configurable maximum iteration limit
- Abort support through the Stop action
- Repeated-tool-call detection
- Workspace boundary checks
- Optional snapshots before editing existing files

## Sessions and project memory

Sessions are kept in memory while active and recent sessions are persisted by the extension for later access. Users can create, clear, restore, pin, and delete sessions from the chat interface.

When enabled, project memory is stored at:

```text
.nightfall/project-memory.md
```

The memory system records concise, durable project facts such as architecture decisions, conventions, commands, and important paths. Secrets, personal data, guesses, and transient requests should not be stored.

## MCP integration

MCP servers are configured through the `localAgent.mcpServers` workspace setting.

Local servers can be defined with a command and arguments. Remote servers can use either streamable HTTP or SSE transport. MCP tools are discovered when an agent run begins and are exposed to the model during that run.

MCP calls require approval by default.

## Development

Compile the extension:

```bash
npm run compile
```

Run the test suite:

```bash
npm test
```

The agent core is separated from the VS Code adapter so that the core agent loop, HTTP client, and tools can be tested independently.

## Current limitations

- Sessions are intentionally in-memory during active use
- The extension depends on an OpenAI-compatible model server
- Tool availability depends on the selected agent mode and configured permissions
- Plan mode is restricted to Markdown files under `docs/` and `.agents/`
- MCP server failures are reported but do not prevent other configured servers from loading

## License

NIGHTFALL is released under the MIT License.