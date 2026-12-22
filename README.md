
# 🤖 Self-Correcting Multi-Agent System


<p align="center">
  <b>An AI-powered multi-agent workflow that writes, reviews, and refines responses through an iterative self-correction loop.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11-blue?logo=python" />
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi" />
  <img src="https://img.shields.io/badge/LangGraph-Agent%20Workflow-orange" />
  <img src="https://img.shields.io/badge/LangChain-Framework-green?logo=langchain" />
  <img src="https://img.shields.io/badge/Groq-LLM-black" />
  <img src="https://img.shields.io/badge/License-Apache%202.0-blue" />
</p>

---

## 🌟 Overview

**Self-Correcting Multi-Agent System** is a lightweight web application that demonstrates how multiple AI agents can collaborate to generate, evaluate, and improve responses.

Built using **FastAPI, LangGraph, LangChain, and Groq**, the application implements a controlled feedback loop involving three specialized agents:

- ✍️ **Writer Agent** – Generates an initial beginner-friendly response.
- 🔍 **Reviewer Agent** – Evaluates the response against predefined quality rules.
- 🛠️ **Reviser Agent** – Improves the response based on reviewer feedback.

The workflow continues until the reviewer approves the response or the maximum revision limit is reached.

## 🎯 Project Objectives

This project explores practical implementation of:

- 🤝 Multi-agent collaboration and role separation.
- 🔄 Iterative feedback and self-correction.
- 🧠 LLM-powered content generation and refinement.
- 📊 Structured evaluation using Pydantic.
- 🔀 Conditional routing and cyclic workflows with LangGraph.
- ⚡ Workflow event tracking through a FastAPI interface.
- 🖥️ Integration of LLM-powered agents into a browser-based application.

> 💡 **Project Focus:** Demonstrating how a multi-agent architecture can improve generated responses through structured evaluation and iterative refinement.

**Note:** This is an educational and prototyping project, not a production-ready autonomous agent system.

---

## 🖥️ Application Preview

<p align="center">
  <img src="Outputs/Screenshot%202026-12-22%20233231.png" alt="Self-Correcting Multi-Agent System Interface" width="90%" />
</p>

<p align="center">
  <i>Interactive interface showcasing the Writer → Reviewer → Reviser workflow.</i>
</p>

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🤖 Multi-Agent Architecture | Three specialized agents with distinct responsibilities |
| ✍️ Content Generation | Creates structured, beginner-friendly responses |
| 🔍 Intelligent Review | Evaluates generated content using predefined rules |
| 🛠️ Self-Correction | Refines drafts using reviewer feedback |
| 🔄 Feedback Loop | Supports repeated review and revision cycles |
| 🎯 Conditional Routing | Routes responses based on PASS / REVISE decisions |
| ⚙️ Configurable Revisions | Controls the maximum number of revision attempts |
| 📡 Workflow Tracking | Displays agent execution events |
| 🌐 Web Interface | Interactive browser-based application |
| 💻 CLI Support | Run the workflow directly from the terminal |

---

## 🏗️ Agent Architecture

The system consists of three cooperating agents coordinated through a LangGraph state machine.

### ✍️ 1. Writer Agent

**Responsibility:** Initial Content Generation

- Understands the user's topic.
- Generates an initial explanation.
- Uses simple language and an everyday analogy.
- Includes a small, concrete example.

### 🔍 2. Reviewer Agent

**Responsibility:** Quality Evaluation

Evaluates the Writer's response against four predefined criteria:

1. Beginner-friendly explanation.
2. Presence of an everyday analogy.
3. Inclusion of a concrete example.
4. Relevance to the requested topic.

Uses **Pydantic structured output** to return a decision:

- ✅ `PASS` – Response satisfies the review criteria.
- 🔄 `REVISE` – Response requires improvement.

### 🛠️ 3. Reviser Agent

**Responsibility:** Response Improvement

- Receives the original topic.
- Examines the current draft.
- Reads the reviewer's feedback.
- Generates an improved response.
- Sends the revised draft back for another evaluation.

---

## 🔄 Workflow Architecture

The agents communicate through a shared LangGraph state.

```text
                 🚀 START
                     |
                     ▼
              ✍️ WRITER AGENT
                     |
              Initial Draft
                     |
                     ▼
             🔍 REVIEWER AGENT
                     |
              ┌──────┴──────┐
              |             |
           ✅ PASS       🔄 REVISE
              |             |
              ▼             ▼
             END      🛠️ REVISER AGENT
                            |
                     Improved Draft
                            |
                            ▼
                    🔍 REVIEWER AGENT
                            |
                     Evaluation Loop
                            |
                    Revision Limit?
                            |
                            ▼
                           END
```

### 🧩 Workflow Execution Logic

| Stage | Agent | Action |
|---|---|---|
| 01 | Writer | Generates the initial draft |
| 02 | Reviewer | Evaluates the draft |
| 03 | Reviser | Improves the draft if required |
| 04 | Reviewer | Re-evaluates the revised response |
| 05 | Workflow | Ends on PASS or revision limit |

**State Management:** LangGraph maintains the shared workflow state, including the topic, draft, feedback, review decision, and revision count.

---

## 📂 Project Structure

```text
Self-Correcting-Multi-Agent-System/
│
├── 📁 templates/
│   └── index.html
│
├── 📁 static/
│   ├── app.js
│   └── style.css
│
├── 📁 Outputs/
│   └── Screenshot.png
│
├── 📄 backend.py
├── 📄 app.py
├── 📄 requirements.txt
├── 📄 .env.example
├── 📄 .gitignore
├── 📄 LICENSE
└── 📄 README.md
```

### 📌 File Descriptions

| File | Purpose |
|---|---|
| `backend.py` | Implements agents, LangGraph workflow, routing, and CLI execution |
| `app.py` | FastAPI application and API endpoints |
| `templates/index.html` | Main web application interface |
| `static/app.js` | API integration and dynamic UI updates |
| `static/style.css` | Application styling and responsive design |
| `requirements.txt` | Python project dependencies |
| `.env.example` | Example environment configuration |
| `Outputs/` | Application screenshots and demo captures |

---

## ⚙️ Technology Stack

| Technology | Purpose |
|---|---|
| 🐍 Python | Core programming language |
| ⚡ FastAPI | Backend API framework |
| 🔀 LangGraph | Agent orchestration and workflow management |
| 🧠 LangChain | LLM integration and model interaction |
| 🚀 Groq | LLM inference provider |
| 📦 Pydantic | Structured output validation |
| 🌱 python-dotenv | Environment variable management |
| 🎨 HTML & CSS | Frontend structure and styling |
| ⚡ JavaScript | Frontend interactions and API communication |
| 🧩 Jinja2 | HTML templating |
| 🔌 Uvicorn | ASGI application server |

---

## 📋 Requirements

Before running the application, ensure you have:

- Python 3.10 or later (Python 3.11 recommended).
- pip package manager.
- A valid Groq API key.
- Internet connectivity for API requests.

---

## 🚀 Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Self-Correcting-Multi-Agent-System.git

cd Self-Correcting-Multi-Agent-System
```

### 2️⃣ Create a Virtual Environment

```bash
python -m venv selfcorrect_env
```

### 3️⃣ Activate the Environment

**Windows:**

```bash
selfcorrect_env\Scripts\activate
```

**macOS / Linux:**

```bash
source selfcorrect_env/bin/activate
```

### 4️⃣ Install Dependencies

```bash
python -m pip install --upgrade pip

pip install -r requirements.txt
```

---

## 🔑 Environment Configuration

Create a `.env` file in the project root directory.

```env
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=openai/gpt-oss-20b
MAX_REVISIONS=3
```

### Environment Variables

| Variable | Required | Default | Description |
|---|---|---|---|
| `GROQ_API_KEY` | ✅ Yes | None | Groq API authentication key |
| `GROQ_MODEL` | No | `openai/gpt-oss-20b` | LLM used by the agents |
| `MAX_REVISIONS` | No | `3` | Maximum revision attempts |

🔒 **Security Reminder:** Never commit your `.env` file or expose API credentials publicly.

---

## ▶️ Running the Application

### 🌐 Option 1: Run the Web Application

From the project root:

```bash
python app.py
```

Alternatively, use Uvicorn:

```bash
uvicorn app:app --reload
```

Open the application in your browser:

```text
http://127.0.0.1:8000
```

### 📡 API Documentation

FastAPI automatically provides interactive API documentation:

```text
http://127.0.0.1:8000/docs
```

### 💻 Option 2: Run the CLI Demo

```bash
python backend.py
```

Enter a topic when prompted to execute the Writer → Reviewer → Reviser workflow directly from the terminal.

---

## 🧪 How to Use

1. 🌐 Open the application in your browser.
2. ✏️ Enter a topic or question.
3. 🚀 Click **Run Agent Loop**.
4. ✍️ Observe the Writer Agent generating the initial response.
5. 🔍 Watch the Reviewer Agent evaluate the response.
6. 🛠️ If revision is required, observe the Reviser Agent improving the draft.
7. 🔄 Review the next evaluation cycle.
8. 📊 Explore the execution timeline and final response.

### 💡 Example Topics

- What is an AI agent?
- Explain Retrieval-Augmented Generation (RAG).
- How does a Large Language Model work?
- What is the difference between Machine Learning and Deep Learning?
- How do multi-agent systems collaborate?

---

## 🔌 API Reference

### `GET /`

**Purpose:** Serves the main browser-based application.

### `POST /api/run`

**Purpose:** Executes the multi-agent workflow for the supplied topic.

**Request Body:**

```json
{
  "topic": "What is an AI agent?"
}
```

**Response Structure:**

```json
{
  "topic": "What is an AI agent?",
  "events": [],
  "final_answer": "Generated response...",
  "final_decision": "PASS",
  "revision_count": 1,
  "provider": "Groq",
  "model": "openai/gpt-oss-20b"
}
```

The response includes workflow events, the final generated answer, review decision, revision count, and model information.

---

## ⚠️ Current Limitations

- Requires an active Groq API key and internet connection.
- Model availability and API limits depend on the provider.
- The revision loop stops when the configured revision limit is reached.
- Reviewer decisions depend on LLM-generated structured evaluations.
- Prompt-based review does not guarantee factual correctness.
- No persistent storage of workflow executions.
- Authentication, authorization, and production deployment features are not included.

---

## 🔮 Future Enhancements

- 🧪 Add automated unit and integration tests.
- 🎯 Introduce configurable review criteria.
- 🧠 Add more specialized agents.
- 👤 Implement human-in-the-loop approval.
- 💾 Persist workflow history and agent execution logs.
- 🔁 Add retry mechanisms and API error handling.
- 🔌 Support multiple LLM providers.
- 📈 Introduce evaluation metrics for response quality.
- ☁️ Deploy the application using Docker and cloud infrastructure.

---

## 📜 License

This project is licensed under the **Apache License 2.0**. See the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

**Arun Teja**

Building practical AI, Generative AI, and Agentic AI applications.

<p align="center">
  ⭐ If you find this project interesting, consider giving it a star!
</p>

<p align="center">
  <b>Built with 🤖 AI Agents | 🔄 Self-Correction | 🚀 LangGraph</b>
</p>
