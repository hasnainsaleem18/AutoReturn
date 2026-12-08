# AutoReturn

**An Agentic Unified Intelligent Multi-Platform Communication System**

AutoReturn (called *WorkEase* in much of the code) is a desktop assistant meant to bring Gmail and Slack into one inbox, summarise messages with a local LLM, pull out action items and draft replies. The planned design is voice-first and privacy-first.

Final Year Project, BS Software Engineering, FAST-NUCES Peshawar. **Work in progress.**

## Status

| Area | State |
|---|---|
| Desktop UI (PySide6) | Screens built, running on sample data |
| Gmail and Slack API wrappers | Implemented, not yet connected to the UI |
| Orchestrator and LLM clients (Ollama, mock) | Written, not yet connected to the UI |
| Task extraction (rule-based) | Working |
| SQLite memory store | Written |
| Gmail and Slack agents | Stubs |
| LangChain and RAG memory | Skeletons |
| Voice control, event bus | Planned |

Some files do not run in their current form. See [Known issues](#known-issues).

## Features

### Desktop UI (`UI/`)
- **Sign in / sign up** dialog (simulated; no real accounts)
- **Unified inbox** with sample Gmail and Slack messages, filters (All, Gmail, Slack, Urgent) and sorting
- **Message view** with sample AI analysis (key points, sentiment, action items) and quick or detailed reply suggestions
- **Notifications**, **analytics** and **profile** dialogs
- **Settings** with Gmail and Slack credential forms and setup guides; Quiet Hours and Priority Rules are marked "coming soon"

### Service wrappers
- `UI/gmail_integration.py`: OAuth login, list and read mail, send, mark read or unread, trash
- `UI/slack_integration.py`: channels and DMs, history, unread, send, threads, reactions, search, file upload

### Backend
- `core/orchestrator.py`: message → summary, key points, sentiment, urgency → tasks with priority and deadline, singly or in batches
- `core/llm_client.py`: a common interface for Ollama (`llama3.2:3b` by default) and a keyword-based mock, covering intent, analysis, summaries, tasks and drafts
- `core/models.py`: `Message`, `MessageAnalysis`, `Task`, `Intent`, `Context`, `Notification`
- `algorithms/task_extractor.py`: finds tasks using action verbs, obligation words, urgency keywords and time expressions
- `database/memory.py`: SQLite tables for messages, summaries, tasks and context
- `core/memory/`: context provider interface, with LangChain and Chroma RAG skeletons
- `agents/`: base agent interface, Gmail and Slack stubs

## Architecture

```mermaid
flowchart LR
    G[Gmail agent] --> O[Orchestrator]
    S[Slack agent] --> O
    O <--> L[LLM client<br>Ollama or mock]
    O --> T[Summaries and tasks]
    T --> D[(SQLite)]
    T -.planned.-> U[Desktop UI]
```

## Getting started

Requires Python 3.10+.

```bash
git clone https://github.com/hasnainsaleem18/AutoReturn.git
cd AutoReturn
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install PySide6 google-auth google-auth-oauthlib google-api-python-client slack-sdk aiohttp aiosqlite keyring
```

### Task extractor

```python
from algorithms import TaskExtractor

for task in TaskExtractor().extract_tasks("Please send the report by tomorrow. This is urgent."):
    print(task.priority.name, task.deadline, task.description)
```

### Gmail
1. In Google Cloud Console, enable the Gmail API and create a **Desktop app** OAuth client.
2. Save the downloaded file as `UI/credentials.json`.
3. Run:

```bash
cd UI
python gmail_integration.py
```

### Slack
1. Create an app at [api.slack.com/apps](https://api.slack.com/apps), add the bot scopes for channels, DMs, chat and users, and install it.
2. Put your bot token in place of the placeholder at the bottom of `UI/slack_integration.py`.
3. Run `python slack_integration.py` from `UI/`.

Never commit credentials or tokens.

### Test scripts
- `gmail_read_send.py` reads the latest five emails, then **sends a test email to a hard-coded address**. Change the recipient first.
- `slack_api_test.py` sends a direct message; fill in the token and user ID first.

## Known issues

| Where | Problem |
|---|---|
| `core/llm_client.py` | Syntax error (a prompt string is missing its opening). Also blocks every import from `core` |
| `database/memory.py` | Syntax error in `MemoryStore.__init__` |
| `examples/message_processing_demo.py`, `examples/simple_demo.py` | Syntax errors (unclosed strings) |
| `UI/main.py` | Imports `workease_app`; the file is `autoreturn_app.py` |
| `UI/autoreturn_app.py` | Imports `NotificationDialog`; the class is `AutoReturnNotificationDialog`. `ProfileDialog` is also called with the wrong arguments |
| `requirements.txt` | Lists `sqlite3`, which pip cannot install, and `PyQt6`, while the UI uses PySide6 |

The guides in the repository were written against the intended design, so some of their commands and file names do not match the current code.

## Project structure

```
AutoReturn/
├── UI/                  # PySide6 app, dialogs, styles, Gmail and Slack wrappers
├── core/                # Orchestrator, LLM clients, models, memory providers
├── agents/              # Agent interface, Gmail and Slack stubs
├── algorithms/          # Task extraction
├── database/            # SQLite memory store
├── config/              # LangChain and RAG settings
├── examples/            # Pipeline demos
├── DOCUMENTATION/       # Vision, requirements, architecture, design, standards
├── dev/specs/           # Design, requirements, task plan, upgrade guide
├── gmail_read_send.py   # Gmail API test
├── slack_api_test.py    # Slack API test
└── *.pdf                # Project reports and mid-term presentations
```

## Documentation

- [Quick start](QUICK_START.md) and [backend overview](BACKEND_README.md)
- [Project documentation](DOCUMENTATION/README.md)
- [Design](dev/specs/autoreturn/design.md), [requirements](dev/specs/autoreturn/requirements.md), [task plan](dev/specs/autoreturn/tasks.md)
- [Project report (V3)](AutoReturn_Report_V3.pdf)

## Team

- **Hasnain Saleem**
- **Alishba Tariq**
- **Kashan Saeed**

**Supervisor:** Dr. Nouman Azam, Associate Professor, Department of Computer Science, FAST-NUCES Peshawar
