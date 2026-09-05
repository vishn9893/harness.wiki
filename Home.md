# NIGHTFALL // Local Agent

A local-first VS Code coding agent for OpenAI-compatible models, built for private, transparent, and controlled software development.

Welcome to the NIGHTFALL repository wiki.

NIGHTFALL is a local-first coding agent for Visual Studio Code. It connects to OpenAI-compatible servers, including local `llama.cpp` deployments, so you can explore, modify, debug, and understand code while keeping project data under your control.

## What you can do

- Chat with a coding agent inside VS Code
- Connect to local or remote OpenAI-compatible models
- Search, read, edit, and inspect workspace files
- Run approved terminal commands
- Review Git diffs
- Attach files and skills to agent sessions
- Connect external tools through MCP
- Use automatic context compaction
- Save project memory and restore file snapshots
- Work in ask, code, debug, explore, general, and plan modes

## Quick start

```bash
npm install
npm run compile
npm test
```

Open the project in VS Code, press `F5`, and run **Local Agent: Open Chat**.

By default, NIGHTFALL connects to:

```text
http://127.0.0.1:8082/v1
```

## Wiki guide

- [[NIGHTFALL Local Agent — Repository Guide]]
- [[Configuration and Settings]]
- [[Agent Modes]]
- [[Permissions and Safety]]
- [[MCP Integration]]
- [[Development Guide]]

## Project principles

NIGHTFALL is built around four principles:

1. **Local-first** — support local models and avoid unnecessary cloud dependencies.
2. **User-controlled actions** — writes, terminal commands, and external tools require approval by default.
3. **Transparent execution** — inspect files, use tools, and verify results rather than guessing.
4. **Practical developer experience** — provide sessions, project memory, snapshots, and context management in one VS Code workflow.

For installation, configuration, architecture, and development details, see the repository guide.