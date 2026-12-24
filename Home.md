Agent Robert is a local-first, multi-agent desktop assistant powered by Ollama. It combines a Tkinter chat interface, specialized agents, a live activity view, and session workspaces for documents, code, files, and optional integrations.

## Start here

- [Project overview and architecture](Agent-Robert:-A-Local%E2%80%90First,-Multi%E2%80%90Agent-Desktop-Assistant)
- [README and installation](https://github.com/siligen/AgentRobert/blob/main/README.md)
- [Source repository](https://github.com/siligen/AgentRobert)

## What it can do

- Chat with local Ollama models and stream responses
- Attach documents or images for text or vision-capable models
- Delegate work to specialist agents and tools
- Generate and edit documents, create and debug code, and manage files
- Use document, novel, Python development, and headless GUI verification skills
- Run Git and SSH workflows with approval checks
- Use optional email, Telegram, and WhatsApp integrations
- Keep outputs in a session-specific workspace

## Quick start

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
ollama pull qwen2.5:7b
python -m src.ui.agent_ui
```

On Windows, activate the environment with `.venv\Scripts\Activate.ps1`. Agent Robert requires an active virtual environment and may stop at startup if one is not detected.

## Important

The core chat experience uses local Ollama inference. Optional email, Telegram, WhatsApp, Git network operations, and SSH can contact external services. Review credentials and permissions before enabling integrations, and keep credentials out of commits.
