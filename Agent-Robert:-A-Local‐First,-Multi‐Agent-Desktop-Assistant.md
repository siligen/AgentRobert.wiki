> **A desktop assistant with a local-model heart and a team of specialist agents.** Agent Robert pairs an Ollama-powered orchestrator with a live activity view, a session workspace, and tools for documents, code, files, and optional communications.

## At a glance

| | |
|---|---|
| **Project** | [siligen/AgentRobert](https://github.com/siligen/AgentRobert) |
| **Language** | Python |
| **Interface** | Tkinter desktop application |
| **Model runtime** | Ollama, accessed through LangChain’s Ollama integration |
| **Default model** | `gemma4:31b` |
| **Core idea** | One orchestrator delegates work to specialized sub-agents and tools |
| **License** | Apache License 2.0, according to the repository’s `LICENSE` file |

## The idea: one assistant, many specialists

Agent Robert is designed as more than a chat window. A user gives it a task; a **master orchestrator** plans and delegates the work to specialized sub-agents, which can use tools to inspect documents, create files, analyze code, or perform other supported operations. The desktop app makes that process visible through a live visualization of the orchestrator, agents, and tools.

The project’s defining choice is local-first model inference: its core LLM connection points to Ollama on the user’s machine rather than requiring a hosted model API. Optional features—including email, Telegram, WhatsApp, Git network operations, and SSH—can still involve external services.

## How a task moves through the system

```mermaid
flowchart TD
    U[User in desktop chat] --> UI[Tkinter application]
    UI --> Q[Sequential task queue]
    Q --> O[DocumentAIEngine orchestrator]
    O -->|plans and delegates| A[Specialized sub-agent]
    A --> T[Document, code, filesystem, or communication tools]
    T --> W[Session workspace and task outputs]
    A -->|result| O
    O --> UI
    UI --> V[Live agent and tool visualization]
```

The application in `src/ui/agent_ui.py` creates a session-specific workspace and passes its location to the engine through `AGENT_WORKSPACE`. `DocumentAIEngine`, in `src/core/document_engine.py`, initializes the Ollama chat model, assembles the toolset, and runs the orchestration loop. Sub-agents receive their own task context and can use the tools needed to carry it out; the orchestrator then presents the result in the chat.

## The desktop experience

The UI brings the workflow into one place:

- **Chat and file attachment:** Ask for help in a conversation or attach a supported local file or image as context.
- **Streaming responses:** Model output is streamed while it is generated, improving progress visibility and hang detection.
- **Cancellable work:** STOP controls can cancel active tool execution and subprocesses.
- **Vision support:** Attach images and ask questions when a vision-capable Ollama model is selected.
- **Model selection:** Choose from models available through the local Ollama service.
- **Live system map:** See the orchestrator, spawned agents, active tools, statuses, and token counts.
- **Workspace awareness:** View the active session’s workspace path and find generated artifacts there.
- **Communication setup:** Configure optional email, Telegram, or WhatsApp credentials through the app.
- **Chat export:** Save conversation history in supported formats.

The visualizer is more than decoration: the UI updates it in response to pipeline events such as agent starts, tool calls, and completions.

## The toolbelt

The tools are organized by role rather than packed into the UI module:

| Area | Examples |
|---|---|
| **Documents** | Read supported text, PDF, Word, spreadsheet, presentation, and image-metadata formats; create Word documents and other workspace files |
| **Code** | Write and patch source files, create Python environments, install packages, run scripts, and return diagnostics after Python execution failures |
| **Code understanding and checks** | Map Python structures with Tree-sitter; verify Python syntax with `ast` and compilation with `py_compile` |
| **Files and system context** | List directories, find files, search file contents, copy files or folders, and inspect workspace context |
| **Knowledge retrieval** | Parse and chunk documents, embed content through Ollama, persist vectors locally, and retrieve relevant chunks |
| **Skills** | Discover `SKILL.md` files in `skills/` directories and add their summaries to agent prompts |
| **Version control and remote access** | Run Git workflows and SSH commands |
| **Communications** | Fetch unread mail, draft or send email, handle Telegram messages, and send or draft WhatsApp messages |

Most of the tool implementations live under `src/tools/`, including `document_engine.py`’s collaborators: `system_tools.py`, `code_exec_tools.py`, `code_map_tools.py`, `rag_manager.py`, `skill_manager.py`, `vcs_network_tools.py`, and `communication_tools.py`.

The bundled skills currently cover document generation, novel creation, Python development, and headless GUI verification. Skill instructions are loaded from `skills/*/SKILL.md` and can guide agents through specialized workflows.

## Workspace, memory, and outputs

At startup, the application creates a session directory beneath `workspace/` and sets `AGENT_WORKSPACE` to that location. Relative writes are generally routed to the workspace; `APP_START_DIR` provides a second location for certain read and search operations. This helps keep generated outputs and session-specific RAG indexes grouped together.

The RAG pipeline in `src/tools/rag_manager.py` follows a straightforward path:

1. Parse a supported file into text.
2. Split the text into overlapping chunks.
3. Request embeddings from Ollama.
4. Save vectors and text metadata locally.
5. Embed a query and return the most similar chunks.

The orchestrator’s system instructions restrict direct RAG retrieval by the master agent: retrieval is intended to be delegated to a sub-agent when needed. Skills are separate from RAG: `SkillManager` discovers `SKILL.md` files and exposes their names and paths in agent context.

## Getting started

### Prerequisites

- Python 3.10 or later
- Ollama installed and running locally
- Tkinter, usually included with Python; some Linux distributions package it separately
- An Ollama model that supports tool calling
- A vision-capable Ollama model for image attachment workflows

### Install and launch

From the repository root:

```bash
python -m venv .venv
```

Activate the virtual environment before installing dependencies or starting the app:

```bash
# Linux/macOS
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

```bash
python -m pip install -r requirements.txt
ollama pull qwen2.5:7b
python -m src.ui.agent_ui
```

Agent Robert performs a virtual-environment startup check and shows an error if one is not active. The app discovers installed Ollama models and expects Ollama at `http://localhost:11434` by default. Select a tool-compatible model in the app; `llama3.1:8b` and `gemma4:31b` are alternatives, with `gemma4:31b` generally requiring substantially more memory.

For vision tasks, select an Ollama model that supports image input. The Attach File control can add documents or images to the task context.

## External services and safety boundaries

Agent Robert can run its core model inference locally, but “local-first” does not mean every feature is offline. Email, Telegram, WhatsApp, Git network operations, and SSH can contact external services.

The code includes approval checks for selected network-sensitive operations such as Git clone, pull, push, and SSH. Communication features use locally stored configuration in `config/credentials.md`; email sending also checks an `AUTHORIZED_OWNER` address and can fall back to draft mode for other recipients. Treat credentials as secrets, keep them out of commits, and review external-operation settings before enabling integrations.

**Important boundary:** The workspace is a routing convention used by the tools, not proof that every operation is isolated by an operating-system sandbox. Some tools accept absolute paths, and SSH performs remote commands. Use the assistant only with files, credentials, and permissions you are comfortable granting.

## Repository map

```text
src/
  core/
    document_engine.py       Orchestration engine, model setup, file handling, agent spawning
  tools/
    code_exec_tools.py       Code-file, environment, execution, and debugging tools
    code_map_tools.py        Code mapping and Python syntax/compile checks
    communication_tools.py   Email, Telegram, and WhatsApp integrations
    rag_manager.py           Parsing, chunking, Ollama embeddings, local vector search
    skill_manager.py         Discovery of filesystem-based SKILL.md instructions
    system_tools.py          Workspace-aware filesystem and search operations
    vcs_network_tools.py     Git and SSH operations
  ui/
    agent_ui.py              Tkinter desktop application and live pipeline visualization
skills/
  document_generator/        Word and document-generation workflows
  headless_gui_verification/ GUI automation verification
  novel_creation/            Long-form writing workflows
  python_dev/                Python development guidance
```

## Documentation status

The repository README and this overview describe the Apache License 2.0. Python setup uses `requirements.txt` inside an active virtual environment; optional integrations may require additional service configuration as described in the repository setup documentation.

## Explore the code

- [README and setup instructions](https://github.com/siligen/AgentRobert/blob/main/README.md)
- [Orchestration engine](https://github.com/siligen/AgentRobert/blob/main/src/core/document_engine.py)
- [Desktop UI](https://github.com/siligen/AgentRobert/blob/main/src/ui/agent_ui.py)
- [Tool modules](https://github.com/siligen/AgentRobert/tree/main/src/tools)
- [License file](https://github.com/siligen/AgentRobert/blob/main/LICENSE)