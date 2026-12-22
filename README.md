# Self-Correcting Multi-Agent System

A lightweight web demo of a self-correcting AI workflow built with **FastAPI**, **LangGraph**, **LangChain**, and **Groq**.

The application uses three cooperating agents:

1. **Writer** creates a beginner-friendly draft.
2. **Reviewer** evaluates the draft against a fixed set of rules.
3. **Reviser** improves the draft using the reviewer’s feedback.

The reviewer can send work back to the reviser, creating a controlled correction loop until the draft is accepted or the revision limit is reached.

## Why This Project?

This project is useful for learning how to:

- Build a multi-agent workflow instead of making one model call.
- Define roles and responsibilities for different agents.
- Use LangGraph to coordinate nodes, conditional routing, and loops.
- Return structured reviewer decisions with Pydantic.
- Stream workflow updates to a FastAPI API and browser UI.
- Add evaluation and revision behavior to generated content.
- Run an interactive LangGraph/LangChain demo with a Groq-hosted model.

It is intended as an educational and prototyping example, not a production agent system.

## How It Looks

![Self-Correcting Multi-Agent System interface](Outputs/Screenshot%202026-12-22%20233231.png)

The interface shows the Writer → Reviewer → Reviser workflow, a topic input, and the controls used to run the agent loop.

## Features

- Browser-based FastAPI interface
- Writer, reviewer, and reviser roles
- Conditional `PASS` / `REVISE` reviewer routing
- Configurable revision limit
- Structured Groq model output
- Execution trace for agent activity
- Final answer and revision summary
- CLI execution through `backend.py`
- Enter-key support and responsive layout

## Agent Workflow

```text
START
  ↓
Writer
  ↓
Reviewer
  ├── PASS ──→ END
  └── REVISE ──→ Reviser ──→ Reviewer
                         │
                         └── revision limit reached ──→ END
```

The writer produces a draft of approximately 120–160 words with simple language, an everyday analogy, and a concrete example. The reviewer checks that beginner-friendly requirements, analogy, example, and topic focus are present. The reviser updates the draft when the reviewer selects `REVISE`.

## Project Structure

```text
.
├── app.py                 # FastAPI application, routes, and static/template setup
├── backend.py             # LangGraph agents, workflow, routing, and CLI demo
├── requirements.txt       # Python dependencies
├── LICENSE                # Apache License 2.0
├── README.md              # Project documentation
├── templates/
│   └── index.html         # Main browser interface
├── static/
│   ├── app.js             # API calls, timeline rendering, and result updates
│   └── style.css          # Application layout and responsive styling
└── Outputs/
    └── Screenshot ...      # Application screenshots and demo output
```

## File Guide

### `app.py`

Creates the FastAPI application, mounts `static/`, loads Jinja templates, serves `/`, and provides `POST /api/run`. It validates topic input and converts workflow failures into HTTP 500 responses.

### `backend.py`

Contains the core LangGraph implementation:

- loads environment variables;
- creates the Groq chat model;
- defines structured `Review` output;
- implements the writer, reviewer, and reviser nodes;
- routes `PASS` to completion and `REVISE` back through the reviser loop;
- streams graph updates and prepares API/CLI results.

It can also run directly as a command-line demo.

### `templates/index.html`

Provides the Jinja-rendered page, workflow diagram, topic input, run button, status area, execution timeline, and final answer card.

### `static/app.js`

Handles button and Enter-key actions, sends the topic to `/api/run`, renders each workflow event, escapes generated HTML before timeline rendering, and displays the final answer and revision count.

### `static/style.css`

Defines the visual theme, cards, workflow diagram, timeline, statuses, badges, and mobile responsiveness.

### `requirements.txt`

Lists the application dependencies, including LangGraph, LangChain, LangChain Groq, FastAPI, Uvicorn, Jinja2, python-dotenv, and Pydantic.

### `Outputs/`

Stores screenshots of the application and other demo captures used for documentation or project presentation.

## Requirements

- Python 3.10 or later (Python 3.11 is recommended)
- A Groq API key
- `pip` or a Python environment manager

## Installation

Create and activate a virtual environment:

```bash
python -m venv .venv
```

On Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

On macOS/Linux:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Configuration

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=openai/gpt-oss-20b
MAX_REVISIONS=3
```

| Variable | Required | Default in `backend.py` | Purpose |
|---|---:|---|---|
| `GROQ_API_KEY` | Yes | None | Groq API authentication |
| `GROQ_MODEL` | No | `openai/gpt-oss-20b` | Model used by the agents |
| `MAX_REVISIONS` | No | `3` | Maximum reviser passes before the workflow ends |

Keep `.env` private and do not commit API keys.

## Running the Web Application

From the project root:

```bash
python app.py
```

Open `http://127.0.0.1:8000` in a browser.

Alternatively, run the FastAPI application with Uvicorn:

```bash
uvicorn app:app --reload
```

## Running the CLI Demo

```bash
python backend.py
```

Enter a topic at the prompt, or press Enter to use the default AI-agent example.

## Usage

1. Enter a topic or question.
2. Select **Run Agent Loop**.
3. The writer creates an initial draft.
4. The reviewer returns `PASS` or `REVISE` with feedback.
5. If revision is needed, the reviser updates the draft and the reviewer checks it again.
6. Review the execution trace and final answer in the browser.

Example topics:

- “What is an AI agent?”
- “Explain recursion in programming.”
- “What is RAG?”

## API

### `POST /api/run`

Request:

```json
{
  "topic": "What is an AI agent?"
}
```

The response includes the topic, workflow events, final answer, final decision, revision count, provider, and model.

## Limitations

- Requires a valid Groq API key and network access.
- Model availability and pricing may change.
- The loop stops after `MAX_REVISIONS`, even if the reviewer would prefer further changes.
- Review rules are prompt-based and are not a substitute for deterministic tests.
- No persistence, authentication, or production queueing is included.

## Technology Stack

- Python
- FastAPI
- Uvicorn
- LangGraph
- LangChain
- LangChain Groq
- Groq
- Pydantic
- Jinja2
- HTML, CSS, and JavaScript

## Possible Extensions

- Add automated tests for routing and API behavior
- Make review rules configurable
- Add human approval or configurable stopping criteria
- Support multiple model providers
- Persist runs and execution traces
- Add retry and rate-limit handling
- Improve loading, error, and empty states
- Add authentication for deployment

## License

This project is licensed under the [Apache License 2.0](LICENSE).
