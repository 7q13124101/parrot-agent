# 🦜 Parrot-Agent

**Parrot-Agent** is a powerful Autonomous AI Agent system built with Python. The system focuses on precise contextual reasoning, executing tasks through Reasoning Loops, and providing flexibility in deploying Large Language Models (LLMs).

## 🚀 Core Features

- **Stateful Reasoning:** Uses **LangGraph** to manage state and create reasoning cycles, giving the Agent the ability to self-correct and think logically.
- **Flexible Model Backend:** Supports seamless switching between **Ollama** (Development), **vLLM** (Production), and Cloud APIs like **Gemini/OpenAI**.
- **Advanced RAG:** Integrates **BGE-M3** Embeddings with **ChromaDB** for multilingual knowledge retrieval and deep contextual understanding.
- **Modern Tech Stack:** Utilizes **uv** for blazing-fast package management and **FastAPI** to provide high performance for external connections.

## 🏗 Project Structure

```text
parrot-agent/
├── app/
│   ├── core/           # System configuration, environment variables
│   ├── agents/         # LangGraph logic definitions & Prompts
│   ├── tools/          # Tools for the Agent to use
│   ├── db/             # Vector DB connection (ChromaDB)
│   └── main.py         # FastAPI entry point
├── pyproject.toml      # Dependency management (uv)
└── README.md
```

## 🛠 Model Stack (Local)

The project is optimized to run locally on Docker to ensure privacy and performance:

- **LLM (Reasoning):** `qwen3:8b` (Main Brain) & `qwen2.5:7b` (Sub-agent).
- **Embedding:** `bge-m3:latest` (Context and Vector processing).

## ⚡ Quick Start

**1. Requirements:** Ensure uv is installed.

**2. Clone and install dependencies:**

```bash
git clone https://github.com/7q13124101/parrot-agent.git
cd parrot-agent
uv venv
uv sync
```

**3. Configuration:**

Create a `.env` file in the root directory to configure your models and system settings:

```env
ENVIRONMENT=development
OLLAMA_BASE_URL=http://localhost:11434
# OPENAI_API_KEY=your_openai_api_key_here
```

**4. Activate the environment:**

- Windows: `.venv\Scripts\activate`
- macOS/Linux: `source .venv/bin/activate`

**5. Launch the API:**

```bash
uv run uvicorn app.main:app --reload
```

## 🛤 Roadmap

- [x] Set up the environment with `uv` and `FastAPI`.
- [ ] Build the basic Workflow using `LangGraph`.
- [ ] Integrate tools for code execution and search.
- [ ] Migrate Backend to `vLLM` for Production optimization.
- [ ] Develop a control interface (Agent Dashboard).

## 📄 License

This project is distributed under the MIT License.
# parrot-agent
