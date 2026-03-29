# 🤖 Multi AI Agent — Complete Project Guide

> **A production-grade Multi AI Agent system powered by LangGraph, Groq, and Tavily — with a full LLMOps pipeline deployed to AWS ECS Fargate via Jenkins CI/CD.**

This isn't just a README — it's a **complete, end-to-end tutorial**. By the time you finish reading, you'll understand every single file, every design decision, how the data flows from the user's browser to the LLM and back, and how the entire system gets containerised and deployed to the cloud through an automated pipeline.

---

## 📑 Table of Contents

| #  | Section |
|----|---------|
| 1  | [What This Project Actually Does](#-1-what-this-project-actually-does) |
| 2  | [High-Level Architecture](#-2-high-level-architecture) |
| 3  | [Tech Stack — Every Tool and Why It's Here](#-3-tech-stack--every-tool-and-why-its-here) |
| 4  | [Project Structure — File by File Breakdown](#-4-project-structure--file-by-file-breakdown) |
| 5  | [Deep Dive — The Application Code](#-5-deep-dive--the-application-code) |
| 6  | [The ReAct Agent — How the AI Actually Thinks](#-6-the-react-agent--how-the-ai-actually-thinks) |
| 7  | [End-to-End Data Flow — From Click to Response](#-7-end-to-end-data-flow--from-click-to-response) |
| 8  | [Environment Variables & API Keys](#-8-environment-variables--api-keys) |
| 9  | [Local Setup & Running the Project](#-9-local-setup--running-the-project) |
| 10 | [Dockerisation — Containerising the App](#-10-dockerisation--containerising-the-app) |
| 11 | [Jenkins CI/CD Pipeline — Stage by Stage](#-11-jenkins-cicd-pipeline--stage-by-stage) |
| 12 | [SonarQube — Code Quality Analysis](#-12-sonarqube--code-quality-analysis) |
| 13 | [AWS Deployment — ECR + ECS Fargate](#-13-aws-deployment--ecr--ecs-fargate) |
| 14 | [Complete LLMOps Pipeline Diagram](#-14-complete-llmops-pipeline-diagram) |

---

## 🎯 1. What This Project Actually Does

This project builds a **Multi AI Agent Chatbot** — a web application where a user can:

1. **Define a custom AI persona** (e.g., "You are a Python expert", "You are a travel guide")
2. **Choose between different LLM models** (Meta's Llama 3 family via Groq)
3. **Optionally enable live web search** (via Tavily) so the agent can fetch real-time information
4. **Ask any question** and receive an intelligent, context-aware response

The key innovation here is the **ReAct (Reasoning + Acting) Agent pattern** built using LangGraph. The AI doesn't just generate text — it can **reason about whether it needs to search the web**, perform the search, and then synthesise a final answer based on both its training data and live search results.

**Example Use Case:** You ask "What's the weather in Lahore right now?" with web search enabled. The agent realises it doesn't have real-time data, triggers a Tavily web search, receives the current weather data, and then presents a clean, natural-language answer.

---

## 🏗️ 2. High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        USER'S BROWSER                               │
│                    (http://<host>:8501)                              │
└────────────────────────────┬────────────────────────────────────────┘
                             │ HTTP Request (User Query)
                             ▼
┌─────────────────────────────────────────────────────────────────────┐
│                     STREAMLIT FRONTEND                              │
│                     (app/frontend/ui.py)                            │
│                                                                     │
│  • Page Config & Title                                              │
│  • System Prompt Input (Text Area)                                  │
│  • Model Selector (Dropdown)                                        │
│  • Web Search Toggle (Checkbox)                                     │
│  • User Query Input (Text Area)                                     │
│  • "Ask Agent" Button                                               │
│                                                                     │
│  Sends POST request to http://127.0.0.1:9999/chat                  │
└────────────────────────────┬────────────────────────────────────────┘
                             │ POST /chat (JSON payload)
                             ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      FASTAPI BACKEND                                │
│                    (app/backend/api.py)                             │
│                                                                     │
│  • Validates model_name against allowed list                        │
│  • Calls get_response_from_ai_agents()                             │
│  • Returns JSON response                                            │
└────────────────────────────┬────────────────────────────────────────┘
                             │ Function Call
                             ▼
┌─────────────────────────────────────────────────────────────────────┐
│                   AI AGENT CORE (LangGraph)                         │
│                   (app/core/ai_agent.py)                           │
│                                                                     │
│  1. Initialise ChatGroq LLM with selected model                    │
│  2. Conditionally attach TavilySearchResults tool                  │
│  3. Create ReAct Agent via create_react_agent()                    │
│  4. Invoke agent with user messages                                │
│  5. Extract final AIMessage content                                │
│  6. Return response string                                         │
└────────────────────────────┬────────────────────────────────────────┘
                             │
                ┌────────────┴────────────┐
                ▼                         ▼
    ┌───────────────────┐     ┌───────────────────────┐
    │    GROQ API        │     │    TAVILY API          │
    │  (LLM Inference)  │     │  (Web Search Engine)   │
    │                   │     │                        │
    │ • llama3-70b-8192 │     │ • Real-time web search │
    │ • llama-3.3-70b   │     │ • Returns top 2 results│
    └───────────────────┘     └───────────────────────┘
```

The system runs **two servers simultaneously** on a single machine:
- **Streamlit** on port `8501` — the user-facing UI
- **FastAPI** on port `9999` — the backend API that handles AI logic

---

## 🛠️ 3. Tech Stack — Every Tool and Why It's Here

| Technology | Role | Why This Choice |
|---|---|---|
| **Python 3.10** | Core language | Industry standard for AI/ML applications |
| **LangGraph** | Agent orchestration framework | Provides the `create_react_agent()` function that implements the ReAct pattern — the agent can reason, decide to use tools, and act on results in a loop |
| **LangChain Core** | Base abstractions | Provides message types (`AIMessage`, `HumanMessage`), tool interfaces, and the foundation that LangGraph builds on |
| **LangChain Groq** | LLM provider integration | `ChatGroq` class connects to the Groq API, which serves Meta's Llama models with ultra-fast inference (tokens/sec is orders of magnitude faster than OpenAI) |
| **LangChain Community** | Tool integrations | Provides `TavilySearchResults` — a ready-made tool wrapper that lets the agent search the web |
| **Groq API** | LLM inference engine | Free tier available, serves Llama 3 models at blazing speed through custom LPU (Language Processing Unit) hardware |
| **Tavily API** | Web search for AI agents | Purpose-built search API designed for LLM agents — returns clean, structured results (not raw HTML like Google) |
| **FastAPI** | Backend REST API | Async-capable, auto-generates Swagger docs, Pydantic-based validation — ideal for ML serving |
| **Pydantic** | Request/Response validation | Validates incoming JSON payloads (model name, messages, etc.) before they hit the agent |
| **Streamlit** | Frontend UI framework | Rapid prototyping of data/AI apps with zero HTML/CSS/JS needed |
| **Uvicorn** | ASGI server | Runs the FastAPI app, handles HTTP connections efficiently |
| **python-dotenv** | Environment management | Loads `.env` file variables into `os.environ` so API keys stay out of source code |
| **Docker** | Containerisation | Packages the entire app + dependencies into a portable image |
| **Jenkins** | CI/CD automation | Automates the build → test → push → deploy pipeline on every code change |
| **SonarQube** | Code quality analysis | Scans for bugs, vulnerabilities, code smells, and technical debt |
| **AWS ECR** | Container registry | Stores Docker images in Amazon's private registry |
| **AWS ECS Fargate** | Serverless container hosting | Runs Docker containers without managing EC2 instances — fully serverless |

---

## 📂 4. Project Structure — File by File Breakdown

```
multi-ai-agent/
│
├── .gitignore                    # Files/folders excluded from git tracking
├── Dockerfile                    # Instructions to containerise the application
├── Jenkinsfile                   # CI/CD pipeline definition (4 stages)
├── requirements.txt              # All Python dependencies
├── setup.py                      # Makes the project pip-installable as a package
│
├── custom_jenkins/
│   └── Dockerfile                # Custom Jenkins image with Docker-in-Docker support
│
└── app/                          # Main application source code
    ├── __init__.py               # Makes 'app' a Python package
    ├── main.py                   # Entry point — launches both backend & frontend
    │
    ├── backend/
    │   ├── __init__.py           # Makes 'backend' a Python package
    │   └── api.py                # FastAPI app with /chat endpoint
    │
    ├── core/
    │   ├── __init__.py           # Makes 'core' a Python package
    │   └── ai_agent.py           # ReAct agent logic (LangGraph + Groq + Tavily)
    │
    ├── config/
    │   ├── __init__.py           # Makes 'config' a Python package
    │   └── settings.py           # Centralised configuration (API keys, allowed models)
    │
    ├── common/
    │   ├── __init__.py           # Makes 'common' a Python package
    │   ├── logger.py             # Logging setup (file-based, daily rotation)
    │   └── custom_exception.py   # Custom exception class with file/line tracing
    │
    └── frontend/
        ├── __init__.py           # Makes 'frontend' a Python package
        └── ui.py                 # Streamlit UI (user-facing interface)
```

**Why so many `__init__.py` files?** Every folder that contains Python code has an `__init__.py` (even if it's empty). This tells Python to treat these folders as **packages**, which enables imports like `from app.core.ai_agent import get_response_from_ai_agents`. Without these files, Python wouldn't know how to resolve the import paths.

---

## 🔬 5. Deep Dive — The Application Code

Let's walk through every single file, line by line, understanding exactly what it does and why.

---

### 5.1 — `setup.py` (Package Installer)

```python
from setuptools import setup, find_packages

with open("requirements.txt") as f:
    requirements = f.read().splitlines()

setup(
    name="MULTI-AI AGENT",
    version="0.1",
    author="Sudhanshu",
    packages=find_packages(),
    install_requires=requirements,
)
```

**What it does:**
- Reads all dependencies from `requirements.txt`
- Registers the project as an installable Python package
- `find_packages()` automatically discovers all sub-packages (any folder with `__init__.py`)
- When you run `pip install -e .`, it installs the package in **editable mode** — meaning changes to the source code are instantly reflected without reinstalling

**Why it matters:** This is why you can do `from app.core.ai_agent import ...` anywhere in the project. The `pip install -e .` command registers `app` as a top-level importable package.

---

### 5.2 — `requirements.txt` (Dependencies)

```
langchain-groq          # ChatGroq class for Groq API interaction
langchain-community     # TavilySearchResults tool for web search
python-dotenv           # Load .env file into environment variables
uvicorn                 # ASGI server to run FastAPI
fastapi                 # REST API framework for the backend
pydantic                # Data validation (used by FastAPI for request models)
streamlit               # Frontend UI framework
langgraph               # Agent orchestration (ReAct agent pattern)
langchain-core          # Base classes: AIMessage, HumanMessage, etc.
```

---

### 5.3 — `app/config/settings.py` (Centralised Configuration)

```python
from dotenv import load_dotenv
import os

load_dotenv()

class Settings:
    GROQ_API_KEY = os.getenv("GROQ_API_KEY")
    TAVILY_API_KEY = os.getenv("TAVILY_API_KEY")

    ALLOWED_MODEL_NAMES = [
        "llama3-70b-8192",
        "llama-3.3-70b-versatile"
    ]

settings = Settings()
```

**Line-by-line breakdown:**

| Line | What It Does |
|---|---|
| `load_dotenv()` | Reads the `.env` file from the project root and loads each `KEY=VALUE` pair into the system environment |
| `GROQ_API_KEY` | Fetches the Groq API key from environment variables — needed to authenticate requests to Groq's LLM API |
| `TAVILY_API_KEY` | Fetches the Tavily API key — needed for the web search tool (the LangChain Tavily tool reads this from `os.environ` automatically) |
| `ALLOWED_MODEL_NAMES` | A whitelist of valid model identifiers. The backend validates incoming requests against this list. Currently supports two Llama 3 variants from Meta |
| `settings = Settings()` | Creates a singleton instance so every other file just does `from app.config.settings import settings` |

**📌 The two available models:**
- `llama3-70b-8192` — Meta's Llama 3 (70 billion parameters, 8192 token context window)
- `llama-3.3-70b-versatile` — Meta's Llama 3.3 (70B, optimised for versatile tasks, longer context)

---

### 5.4 — `app/common/logger.py` (Logging System)

```python
import logging
import os
from datetime import datetime

LOGS_DIR = "logs"
os.makedirs(LOGS_DIR, exist_ok=True)

LOG_FILE = os.path.join(LOGS_DIR, f"log_{datetime.now().strftime('%Y-%m-%d')}.log")

logging.basicConfig(
    filename=LOG_FILE,
    format='%(asctime)s - %(levelname)s - %(message)s',
    level=logging.INFO
)

def get_logger(name):
    logger = logging.getLogger(name)
    logger.setLevel(logging.INFO)
    return logger
```

**What's happening here:**

1. **Creates a `logs/` directory** if it doesn't already exist
2. **Generates a daily log file** with the format `log_2026-03-29.log` — this means each day gets its own log file, making it easy to track issues by date
3. **Configures the log format** as `timestamp - severity - message`, e.g.:
   ```
   2026-03-29 22:45:12,345 - INFO - Received request for model : llama3-70b-8192
   ```
4. **`get_logger(name)`** creates a module-specific logger. When called as `get_logger(__name__)`, the `name` will be the module path (e.g., `app.backend.api`), so you can trace exactly which file generated each log entry

**Where it's used:** Every module in the project calls `logger = get_logger(__name__)` at the top and then uses `logger.info()`, `logger.error()`, etc. throughout. The `logs/` directory is in `.gitignore` so log files don't get pushed to GitHub.

---

### 5.5 — `app/common/custom_exception.py` (Error Handling)

```python
import sys

class CustomException(Exception):
    def __init__(self, message: str, error_detail: Exception = None):
        self.error_message = self.get_detailed_error_message(message, error_detail)
        super().__init__(self.error_message)

    @staticmethod
    def get_detailed_error_message(message, error_detail):
        _, _, exc_tb = sys.exc_info()
        file_name = exc_tb.tb_frame.f_code.co_filename if exc_tb else "Unknown File"
        line_number = exc_tb.tb_lineno if exc_tb else "Unknown Line"
        return f"{message} | Error: {error_detail} | File: {file_name} | Line: {line_number}"

    def __str__(self):
        return self.error_message
```

**Why this exists:** Python's default exceptions only give you a message. This custom exception enriches errors with:
- **The original error message** you provide
- **The actual Python exception** that occurred
- **The exact filename** where the error happened
- **The exact line number** in that file

**Example output:**
```
Failed to get AI response | Error: Connection timeout | File: /app/core/ai_agent.py | Line: 23
```

**How `sys.exc_info()` works:** When you're inside an `except` block, `sys.exc_info()` returns a tuple of `(exception_type, exception_value, traceback)`. The traceback object (`exc_tb`) contains the stack frame with the filename and line number.

---

### 5.6 — `app/core/ai_agent.py` (The Brain — ReAct Agent)

This is the **most important file in the project**. This is where the AI agent is created and invoked.

```python
from langchain_groq import ChatGroq
from langchain_community.tools.tavily_search import TavilySearchResults
from langgraph.prebuilt import create_react_agent
from langchain_core.messages.ai import AIMessage
from app.config.settings import settings

def get_response_from_ai_agents(llm_id, query, allow_search, system_prompt):

    llm = ChatGroq(model=llm_id)

    tools = [TavilySearchResults(max_results=2)] if allow_search else []

    agent = create_react_agent(
        model=llm,
        tools=tools,
        state_modifier=system_prompt
    )

    state = {"messages": query}

    response = agent.invoke(state)

    messages = response.get("messages")

    ai_messages = [message.content for message in messages if isinstance(message, AIMessage)]

    return ai_messages[-1]
```

**Let's break this down step by step:**

#### Step 1 — `ChatGroq(model=llm_id)`
Creates an LLM instance connected to the Groq API. The `llm_id` is something like `"llama3-70b-8192"`. Under the hood, `ChatGroq` uses the `GROQ_API_KEY` from environment variables to authenticate with Groq's servers. Groq runs LLMs on their custom LPU (Language Processing Unit) hardware, which makes inference extremely fast.

#### Step 2 — `TavilySearchResults(max_results=2)`
If the user has enabled web search, this creates a Tavily search tool that returns the **top 2 search results**. Tavily is specifically designed for AI agents — it returns clean, structured data (title, URL, snippet) rather than raw HTML. This tool reads the `TAVILY_API_KEY` from environment variables automatically.

If web search is disabled, `tools` is an empty list `[]`, meaning the agent has no tools and will only rely on its training data.

#### Step 3 — `create_react_agent(model, tools, state_modifier)`
This is the **core LangGraph function**. It creates a ReAct (Reasoning + Acting) agent. Here's what each parameter does:

| Parameter | Description |
|---|---|
| `model` | The LLM to use for reasoning (ChatGroq) |
| `tools` | The list of tools the agent can use (Tavily search, or empty) |
| `state_modifier` | The system prompt — this defines the agent's persona/behaviour. It's prepended to every conversation, shaping how the LLM responds |

#### Step 4 — `agent.invoke(state)`
Sends the user's query into the agent. The agent then enters a **ReAct loop** (explained in detail in Section 6 below).

#### Step 5 — Extracting the final response
The agent's `invoke()` returns a full list of messages — this includes the original query, any tool calls made, tool results, and interim AI thoughts. We filter for only `AIMessage` instances and take the **last one** (`ai_messages[-1]`), which is the agent's final, synthesised answer.

---

### 5.7 — `app/backend/api.py` (FastAPI Backend)

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from typing import List
from app.core.ai_agent import get_response_from_ai_agents
from app.config.settings import settings
from app.common.logger import get_logger
from app.common.custom_exception import CustomException

logger = get_logger(__name__)

app = FastAPI(title="MULTI AI AGENT")

class RequestState(BaseModel):
    model_name: str
    system_prompt: str
    messages: List[str]
    allow_search: bool

@app.post("/chat")
def chat_endpoint(request: RequestState):
    logger.info(f"Received request for model : {request.model_name}")

    if request.model_name not in settings.ALLOWED_MODEL_NAMES:
        logger.warning("Invalid model name")
        raise HTTPException(status_code=400, detail="Invalid model name")

    try:
        response = get_response_from_ai_agents(
            request.model_name,
            request.messages,
            request.allow_search,
            request.system_prompt
        )
        logger.info(f"Successfully got response from AI Agent {request.model_name}")
        return {"response": response}

    except Exception as e:
        logger.error("Some error occurred during response generation")
        raise HTTPException(
            status_code=500,
            detail=str(CustomException("Failed to get AI response", error_detail=e))
        )
```

**Component breakdown:**

#### `RequestState` — Pydantic Model
This defines the **exact shape** of the JSON body that the `/chat` endpoint expects:

```json
{
    "model_name": "llama3-70b-8192",
    "system_prompt": "You are a helpful Python tutor",
    "messages": ["Explain list comprehensions in Python"],
    "allow_search": false
}
```

If the incoming JSON doesn't match this schema (e.g., `model_name` is missing, or `allow_search` isn't a boolean), FastAPI **automatically** returns a 422 Validation Error with details about what went wrong. You don't write a single line of validation code — Pydantic handles it.

#### `chat_endpoint` — The `/chat` Route
1. **Logs the incoming request** with the model name
2. **Validates the model name** against the whitelist in `settings.ALLOWED_MODEL_NAMES`. If someone sends `"model_name": "gpt-4"`, they get a 400 error
3. **Calls the AI agent** via `get_response_from_ai_agents()` (from `ai_agent.py`)
4. **Returns the response** as `{"response": "...the AI's answer..."}`
5. **If anything goes wrong**, wraps the error in `CustomException` (which captures file + line number) and returns a 500 error with debugging info

---

### 5.8 — `app/frontend/ui.py` (Streamlit UI)

```python
import streamlit as st
import requests
from app.config.settings import settings
from app.common.logger import get_logger
from app.common.custom_exception import CustomException

logger = get_logger(__name__)

st.set_page_config(page_title="Multi AI Agent", layout="centered")
st.title("Multi AI Agent using Groq and Tavily New")

system_prompt = st.text_area("Define your AI Agent: ", height=70)
selected_model = st.selectbox("Select your AI model: ", settings.ALLOWED_MODEL_NAMES)
allow_web_search = st.checkbox("Allow web search")
user_query = st.text_area("Enter your query : ", height=150)

API_URL = "http://127.0.0.1:9999/chat"

if st.button("Ask Agent") and user_query.strip():
    payload = {
        "model_name": selected_model,
        "system_prompt": system_prompt,
        "messages": [user_query],
        "allow_search": allow_web_search
    }

    try:
        logger.info("Sending request to backend")
        response = requests.post(API_URL, json=payload)

        if response.status_code == 200:
            agent_response = response.json().get("response", "")
            logger.info("Successfully received response from backend")
            st.subheader("Agent Response")
            st.markdown(agent_response.replace("\n", "<br>"), unsafe_allow_html=True)
        else:
            logger.error("Backend error")
            st.error("Error with backend")

    except Exception as e:
        logger.error("Error occurred while sending request to backend")
        st.error(str(CustomException("Failed to communicate to backend")))
```

**The UI components:**

| Component | Streamlit Widget | Purpose |
|---|---|---|
| System Prompt | `st.text_area` (70px height) | User defines the agent's persona (e.g., "You are a senior data scientist") |
| Model Selector | `st.selectbox` | Dropdown populated from `settings.ALLOWED_MODEL_NAMES` — user picks which Llama model to use |
| Web Search Toggle | `st.checkbox` | When checked, the agent gains the ability to search the web via Tavily |
| User Query | `st.text_area` (150px height) | The actual question the user wants answered |
| Ask Agent Button | `st.button` | Triggers the request. Only fires if there's a non-empty query (`user_query.strip()`) |

**How the frontend talks to the backend:**
The frontend makes a standard HTTP POST request via `requests.post()` to `http://127.0.0.1:9999/chat`. The response is rendered using `st.markdown()` with `unsafe_allow_html=True` so that any formatting (like line breaks) in the AI's response is preserved.

---

### 5.9 — `app/main.py` (The Orchestrator)

```python
import subprocess
import threading
import time
from dotenv import load_dotenv
from app.common.logger import get_logger
from app.common.custom_exception import CustomException

logger = get_logger(__name__)
load_dotenv()

def run_backend():
    try:
        logger.info("starting backend service..")
        subprocess.run(["uvicorn", "app.backend.api:app", "--host", "127.0.0.1", "--port", "9999"], check=True)
    except CustomException as e:
        logger.error("Problem with backend service")
        raise CustomException("Failed to start backend", e)

def run_frontend():
    try:
        logger.info("Starting Frontend service")
        subprocess.run(["streamlit", "run", "app/frontend/ui.py"], check=True)
    except CustomException as e:
        logger.error("Problem with frontend service")
        raise CustomException("Failed to start frontend", e)

if __name__ == "__main__":
    try:
        threading.Thread(target=run_backend).start()
        time.sleep(2)
        run_frontend()
    except CustomException as e:
        logger.exception(f"CustomException occurred : {str(e)}")
```

**This is the entry point of the entire application. Here's the startup sequence:**

```
Step 1: Load environment variables (.env file)
            │
Step 2: Start FastAPI backend in a BACKGROUND THREAD
            │  └→ uvicorn app.backend.api:app --host 127.0.0.1 --port 9999
            │
Step 3: Wait 2 seconds (give the backend time to boot up)
            │
Step 4: Start Streamlit frontend in the MAIN THREAD
               └→ streamlit run app/frontend/ui.py (port 8501)
```

**Why threading?** Both Uvicorn and Streamlit are **blocking** processes — they run forever, listening for requests. If you ran the backend first without threading, the program would never reach the line that starts the frontend. By putting the backend in a separate thread, both servers run concurrently.

**Why the 2-second sleep?** The frontend immediately tries to connect to `http://127.0.0.1:9999/chat` when a user clicks the button. If the backend hasn't finished starting up by then, the connection would fail. The 2-second delay is a safety buffer.

---

## 🧠 6. The ReAct Agent — How the AI Actually Thinks

The ReAct pattern (short for **Reason + Act**) is the core intelligence of this project. Here's how it works under the hood when the agent receives a query:

### When Web Search is DISABLED:

```
User Query: "Explain Python decorators"
        │
        ▼
┌──────────────────────────┐
│  LLM (ChatGroq/Llama 3)  │
│                          │
│  Has no tools available  │
│  Generates answer from   │
│  training data directly  │
└──────────┬───────────────┘
           │
           ▼
     Final Answer
```

This is a simple, direct generation — the LLM uses its parametric knowledge (what it learned during training) to answer.

### When Web Search is ENABLED:

```
User Query: "What are today's top tech headlines?"
        │
        ▼
┌──────────────────────────────────────────────────────────────┐
│                    ReAct Loop (LangGraph)                     │
│                                                              │
│  STEP 1 — REASON:                                            │
│  "I need current information. My training data is not        │
│   up-to-date. I should use the search tool."                 │
│                                                              │
│  STEP 2 — ACT:                                               │
│  → Calls TavilySearchResults("today's top tech headlines")   │
│  ← Receives: [{title: "...", url: "...", snippet: "..."},    │
│               {title: "...", url: "...", snippet: "..."}]    │
│                                                              │
│  STEP 3 — REASON:                                            │
│  "I now have the search results. Let me synthesise a         │
│   coherent answer from this data."                           │
│                                                              │
│  STEP 4 — RESPOND:                                           │
│  Generates a clean, natural-language summary combining       │
│  the search results                                          │
└──────────────────────────────────────────────────────────────┘
```

**Key insight:** The agent **decides on its own** whether to use the search tool. If you ask "What is 2+2?" with search enabled, the agent will recognise it doesn't need to search and will answer directly. But if you ask "What did the UN Secretary General say today?", it will realise it needs fresh data and trigger a search. This decision-making is the "Reasoning" part of ReAct.

---

## 🔄 7. End-to-End Data Flow — From Click to Response

Here's the **complete journey** of a single user interaction:

```
1. USER types a query in the Streamlit text area and clicks "Ask Agent"
                │
2. ui.py constructs a JSON payload:
   {
     "model_name": "llama3-70b-8192",
     "system_prompt": "You are a travel expert",
     "messages": ["Best places to visit in Japan?"],
     "allow_search": true
   }
                │
3. ui.py sends HTTP POST to http://127.0.0.1:9999/chat
                │
4. api.py receives the request, Pydantic validates the JSON
                │
5. api.py checks: is "llama3-70b-8192" in ALLOWED_MODEL_NAMES? → YES ✓
                │
6. api.py calls get_response_from_ai_agents(
     "llama3-70b-8192",
     ["Best places to visit in Japan?"],
     True,
     "You are a travel expert"
   )
                │
7. ai_agent.py creates: ChatGroq(model="llama3-70b-8192")
                │
8. ai_agent.py creates: TavilySearchResults(max_results=2)
   (because allow_search=True)
                │
9. ai_agent.py creates ReAct agent with the LLM + Tavily tool + system prompt
                │
10. Agent invoked → enters ReAct loop:
    a. LLM reasons: "Japan travel — I have good knowledge, but let me
       also search for any recent travel advisories or trending spots"
    b. Calls Tavily: search("best places visit Japan 2026")
    c. Receives 2 search results with snippets
    d. LLM synthesises final response combining its knowledge + search results
                │
11. ai_agent.py extracts the last AIMessage → returns string response
                │
12. api.py returns: {"response": "Here are the best places to visit in Japan..."}
                │
13. ui.py receives 200 OK, extracts the response text
                │
14. ui.py renders the response with st.markdown() under "Agent Response" header
                │
15. USER sees the formatted answer in their browser
```

---

## 🔑 8. Environment Variables & API Keys

The project requires **two API keys** stored in a `.env` file at the project root:

```env
GROQ_API_KEY=gsk_your_groq_api_key_here
TAVILY_API_KEY=tvly-dev-your_tavily_api_key_here
```

### How to get these keys:

| Key | Where to Get It | Free Tier? |
|---|---|---|
| `GROQ_API_KEY` | [console.groq.com](https://console.groq.com) → API Keys → Create API Key | ✅ Yes — generous free tier |
| `TAVILY_API_KEY` | [app.tavily.com](https://app.tavily.com) → Sign up → API Key | ✅ Yes — 1000 free searches/month |

> ⚠️ **Critical:** The `.env` file is in `.gitignore` and must **never** be committed to GitHub. For production deployment, these keys are injected as environment variables through AWS ECS Task Definition (see Section 13).

---

## 🚀 9. Local Setup & Running the Project

### Prerequisites
- Python 3.10+
- Groq API key
- Tavily API key

### Step-by-step:

```bash
# 1. Clone the repository
git clone https://github.com/data-guru0/MULTI-AI-AGENT-PROJECTS.git
cd MULTI-AI-AGENT-PROJECTS

# 2. Create and activate virtual environment
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # macOS/Linux

# 3. Install the project as a package (reads requirements.txt automatically)
pip install -e .

# 4. Create .env file in the project root
# Add your API keys (see Section 8)

# 5. Run the application
python app/main.py
```

After running, you'll see:
- Backend (FastAPI) starting on `http://127.0.0.1:9999`
- Frontend (Streamlit) opening in your browser at `http://localhost:8501`

You can also access the **FastAPI auto-generated docs** at `http://127.0.0.1:9999/docs` to test the API directly.

---

## 🐳 10. Dockerisation — Containerising the App

### Main Application Dockerfile

```dockerfile
## Parent image — slim Python 3.10 (minimal OS footprint)
FROM python:3.10-slim

## Prevent Python from writing .pyc files and enable real-time output
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

## Set working directory inside the container
WORKDIR /app

## Install system-level build tools needed by some Python packages
RUN apt-get update && apt-get install -y \
    build-essential \
    curl \
    && rm -rf /var/lib/apt/lists/*

## Copy everything from local project into /app in the container
COPY . .

## Install all Python dependencies via setup.py
RUN pip install --no-cache-dir -e .

## Expose the ports that Streamlit and FastAPI use
EXPOSE 8501
EXPOSE 9999

## Start the application
CMD ["python", "app/main.py"]
```

**Key design decisions:**

| Decision | Why |
|---|---|
| `python:3.10-slim` | Full Python image is ~900MB. The `slim` variant is ~150MB — much faster to build and push |
| `PYTHONDONTWRITEBYTECODE=1` | Prevents creation of `.pyc` files in the container — reduces image size and avoids stale bytecode issues |
| `PYTHONUNBUFFERED=1` | Ensures Python logs appear in real-time in `docker logs` output (otherwise they'd be buffered) |
| `rm -rf /var/lib/apt/lists/*` | Cleans up the apt cache after installing packages — reduces final image size |
| `--no-cache-dir` | Tells pip not to save downloaded packages to cache — again, smaller image |
| Two EXPOSE ports | `8501` for Streamlit (user access), `9999` for FastAPI (internal API) |

### Custom Jenkins Dockerfile (`custom_jenkins/Dockerfile`)

```dockerfile
FROM jenkins/jenkins:lts

USER root

# Install Docker CLI inside Jenkins (Docker-in-Docker pattern)
RUN apt-get update -y && \
    apt-get install -y apt-transport-https ca-certificates curl gnupg software-properties-common && \
    curl -fsSL https://download.docker.com/linux/debian/gpg | apt-key add - && \
    echo "deb [arch=amd64] https://download.docker.com/linux/debian bullseye stable" > /etc/apt/sources.list.d/docker.list && \
    apt-get update -y && \
    apt-get install -y docker-ce docker-ce-cli containerd.io && \
    apt-get clean

# Let Jenkins user run Docker commands
RUN groupadd -f docker && \
    usermod -aG docker jenkins

RUN mkdir -p /var/lib/docker
VOLUME /var/lib/docker

USER jenkins
```

**Why a custom Jenkins image?** Standard Jenkins doesn't have Docker installed. Since the pipeline needs to **build Docker images** (Build & Push stage), Jenkins needs access to Docker. This custom image installs the Docker CLI inside Jenkins and sets up the Docker-in-Docker (DinD) pattern by mounting the Docker socket.

---

## 🔧 11. Jenkins CI/CD Pipeline — Stage by Stage

The `Jenkinsfile` defines a **4-stage pipeline** that automates the entire journey from code to deployment:

```
┌───────────┐    ┌───────────┐    ┌───────────────┐    ┌──────────────┐
│  Stage 1   │───▶│  Stage 2   │───▶│   Stage 3      │───▶│   Stage 4     │
│ Git Clone  │    │ SonarQube  │    │ Build & Push   │    │ Deploy ECS   │
│            │    │  Analysis  │    │  to ECR        │    │  Fargate     │
└───────────┘    └───────────┘    └───────────────┘    └──────────────┘
```

### Stage 1 — Clone GitHub Repository

```groovy
stage('Cloning Github repo to Jenkins') {
    steps {
        script {
            checkout scmGit(
                branches: [[name: '*/main']],
                extensions: [],
                userRemoteConfigs: [[
                    credentialsId: 'github-token',
                    url: 'https://github.com/data-guru0/MULTI-AI-AGENT-PROJECTS.git'
                ]]
            )
        }
    }
}
```

**What happens:** Jenkins pulls the latest code from the `main` branch using the GitHub personal access token stored in Jenkins credentials. This ensures every pipeline run works with the most recent codebase.

### Stage 2 — SonarQube Code Analysis

```groovy
stage('SonarQube Analysis') {
    steps {
        withCredentials([string(credentialsId: 'sonarqube-token', variable: 'SONAR_TOKEN')]) {
            withSonarQubeEnv('Sonarqube') {
                sh """
                ${SONAR_SCANNER_HOME}/bin/sonar-scanner \
                -Dsonar.projectKey=${SONAR_PROJECT_KEY} \
                -Dsonar.sources=. \
                -Dsonar.host.url=http://sonarqube-dind:9000 \
                -Dsonar.login=${SONAR_TOKEN}
                """
            }
        }
    }
}
```

**What happens:** The SonarQube scanner analyses all source code for:
- **Bugs** — logical errors that could crash the application
- **Vulnerabilities** — security issues (e.g., hardcoded credentials)
- **Code Smells** — maintainability issues (e.g., overly complex functions)
- **Technical Debt** — estimated time to fix all issues

The scanner communicates with the SonarQube server (running as a Docker container on port 9000) via the Docker network `dind-network`. The `sonarqube-dind` hostname resolves because both containers are on the same Docker network.

### Stage 3 — Build & Push Docker Image to ECR

```groovy
stage('Build and Push Docker Image to ECR') {
    steps {
        withCredentials([[$class: 'AmazonWebServicesCredentialsBinding', credentialsId: 'aws-token']]) {
            script {
                def accountId = sh(script: "aws sts get-caller-identity --query Account --output text", returnStdout: true).trim()
                def ecrUrl = "${accountId}.dkr.ecr.${env.AWS_REGION}.amazonaws.com/${env.ECR_REPO}"

                sh """
                aws ecr get-login-password --region ${AWS_REGION} | docker login --username AWS --password-stdin ${ecrUrl}
                docker build -t ${env.ECR_REPO}:${IMAGE_TAG} .
                docker tag ${env.ECR_REPO}:${IMAGE_TAG} ${ecrUrl}:${IMAGE_TAG}
                docker push ${ecrUrl}:${IMAGE_TAG}
                """
            }
        }
    }
}
```

**Step-by-step breakdown:**

1. **`aws sts get-caller-identity`** — Retrieves the AWS account ID dynamically (so the pipeline works without hardcoding it)
2. **Constructs the ECR URL** — Format: `<account-id>.dkr.ecr.us-east-1.amazonaws.com/my-repo`
3. **`aws ecr get-login-password`** — Generates a temporary authentication token and pipes it to `docker login` 
4. **`docker build`** — Builds the Docker image from the project's `Dockerfile`
5. **`docker tag`** — Tags the image with the full ECR URL so Docker knows where to push it
6. **`docker push`** — Uploads the image to Amazon ECR (Elastic Container Registry)

### Stage 4 — Deploy to ECS Fargate

```groovy
stage('Deploy to ECS Fargate') {
    steps {
        withCredentials([[$class: 'AmazonWebServicesCredentialsBinding', credentialsId: 'aws-token']]) {
            script {
                sh """
                aws ecs update-service \
                  --cluster multi-ai-agent-cluster \
                  --service multi-ai-agent-def-service-shqlo39p \
                  --force-new-deployment \
                  --region ${AWS_REGION}
                """
            }
        }
    }
}
```

**What happens:** The `aws ecs update-service` command with `--force-new-deployment` tells AWS ECS to:
1. Pull the latest image from ECR
2. Start new task(s) with the updated image
3. Gracefully stop old task(s) (rolling deployment — zero downtime)

---

## 📊 12. SonarQube — Code Quality Analysis

SonarQube runs as a Docker container alongside Jenkins. It provides a dashboard showing:

- **Quality Gate Status** — Pass/Fail based on configurable thresholds
- **Bugs Count** — Potential runtime errors
- **Vulnerabilities** — Security issues
- **Code Smells** — Maintainability concerns
- **Coverage** — What percentage of code is covered by tests
- **Duplications** — Duplicate code blocks

### How Jenkins and SonarQube communicate:

```
┌──────────────────┐         Docker Network         ┌──────────────────┐
│  jenkins-dind    │◄───── dind-network ─────────►│  sonarqube-dind  │
│  Container       │                                │  Container       │
│  Port: 8080      │    DNS: sonarqube-dind:9000    │  Port: 9000      │
└──────────────────┘                                └──────────────────┘
```

Both containers are connected to a custom Docker network called `dind-network`. This allows Jenkins to reach SonarQube via the container name `sonarqube-dind` instead of an IP address (which could change). Docker's built-in DNS handles the name resolution.

---

## ☁️ 13. AWS Deployment — ECR + ECS Fargate

### The Complete AWS Architecture:

```
┌─────────────────────────────────────────────────────────────────┐
│                        AWS Cloud (us-east-1)                     │
│                                                                  │
│  ┌─────────────────┐         ┌──────────────────────────────┐   │
│  │  Amazon ECR      │         │  Amazon ECS (Fargate)         │   │
│  │                  │ ──────▶ │                               │   │
│  │  Docker Image    │  pull   │  ┌────────────────────────┐  │   │
│  │  Repository      │         │  │  Fargate Task           │  │   │
│  │  (my-repo:latest)│         │  │                        │  │   │
│  └─────────────────┘         │  │  Container:             │  │   │
│                               │  │  • Port 8501 (Streamlit)│  │   │
│                               │  │  • Port 9999 (FastAPI)  │  │   │
│                               │  │                        │  │   │
│                               │  │  Env Variables:        │  │   │
│                               │  │  • GROQ_API_KEY        │  │   │
│                               │  │  • TAVILY_API_KEY      │  │   │
│                               │  └────────────────────────┘  │   │
│                               │                               │   │
│                               │  Cluster: multi-ai-agent-     │   │
│                               │           cluster             │   │
│                               └──────────────────────────────┘   │
│                                          │                        │
│                               Public IP: ?.?.?.? (Port 8501)     │
│                                          │                        │
└──────────────────────────────────────────┼────────────────────────┘
                                           │
                                    ┌──────┴──────┐
                                    │  Internet    │
                                    │  User Access │
                                    │  :8501       │
                                    └─────────────┘
```

### AWS Components Explained:

| Component | Role |
|---|---|
| **ECR (Elastic Container Registry)** | A private Docker image registry. Think of it as a private Docker Hub within your AWS account. Jenkins pushes images here after building them |
| **ECS (Elastic Container Service)** | The orchestrator that runs your containers. Manages task scheduling, load balancing, and health checks |
| **Fargate** | The compute engine under ECS. It's **serverless** — you don't manage any EC2 instances. You just define CPU/memory requirements and Fargate handles the infrastructure |
| **ECS Cluster** | A logical grouping of services and tasks. Named `multi-ai-agent-cluster` |
| **Task Definition** | A blueprint for your container — which image to use, port mappings, CPU/memory limits, environment variables |
| **ECS Service** | Ensures your task is always running. If a task crashes, the service automatically restarts it |
| **Security Group** | A virtual firewall. Configured to allow inbound traffic on port `8501` from `0.0.0.0/0` (anywhere) |

### Environment Variables in Production:
In production, API keys are **not** stored in `.env` files. Instead, they're configured directly in the **ECS Task Definition** under the "Environment Variables" section. This is more secure because:
1. Keys never touch the filesystem
2. Keys are encrypted at rest by AWS
3. Keys can be rotated without rebuilding the Docker image

---

## 🔁 14. Complete LLMOps Pipeline Diagram

Here's the **entire pipeline** from a developer making a code change to users accessing the updated application:

```
Developer pushes code to GitHub (main branch)
        │
        ▼
┌──────────────────────────────────────────────────────────────────────┐
│                     JENKINS CI/CD PIPELINE                           │
│                                                                      │
│  ┌──────────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────┐ │
│  │ STAGE 1   │──▶│   STAGE 2     │──▶│   STAGE 3     │──▶│ STAGE 4  │ │
│  │           │   │              │   │              │   │          │ │
│  │ Git Clone │   │  SonarQube   │   │ Docker Build │   │  ECS     │ │
│  │ from      │   │  Code Scan   │   │ + Push to    │   │  Deploy  │ │
│  │ GitHub    │   │  (Quality    │   │  AWS ECR     │   │  Fargate │ │
│  │           │   │   Gate)      │   │              │   │          │ │
│  └──────────┘   └──────────────┘   └──────────────┘   └──────────┘ │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
        │                                                     │
        ▼                                                     ▼
  SonarQube Dashboard                              AWS ECS Fargate
  (Code Quality Report)                       (Live Application on Public IP)
                                                        │
                                                        ▼
                                                  End Users access
                                              http://<PublicIP>:8501
```

### Why This is an "LLMOps" Project (Not Just an App):

This project demonstrates the full **LLMOps lifecycle**, which is the AI-specific counterpart to MLOps:

| LLMOps Concern | How This Project Addresses It |
|---|---|
| **LLM Integration** | Uses Groq API (ChatGroq) for serving Llama 3 models |
| **Agent Architecture** | Implements the ReAct pattern via LangGraph for tool-augmented reasoning |
| **Tool Integration** | Tavily web search as a pluggable tool for real-time information retrieval |
| **API Serving** | FastAPI backend with request validation and structured error handling |
| **Containerisation** | Docker image with optimised layers for reproducible deployments |
| **Code Quality** | SonarQube integration for automated code scanning |
| **CI/CD Automation** | Jenkins pipeline with 4 automated stages |
| **Cloud Deployment** | AWS Fargate for serverless, scalable container hosting |
| **Secret Management** | Environment variables via `.env` (local) and ECS Task Definition (production) |
| **Logging & Monitoring** | Daily log files with structured format and module-level tracing |
| **Error Tracing** | Custom exception class with file/line number extraction |

---

<div align="center">

**Built with ❤️ using LangGraph, Groq, Tavily, FastAPI, Streamlit, Docker, Jenkins, SonarQube, and AWS**

</div>