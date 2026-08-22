# AI Software Engineering Assistant — OpenAI Agents SDK Capstone

[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![OpenAI Agents SDK](https://img.shields.io/badge/OpenAI%20Agents%20SDK-0.2.0+-emerald.svg)](https://github.com/openai/openai-agents-python)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.111+-teal.svg)](https://fastapi.tiangolo.com)
[![React](https://img.shields.io/badge/React-18.3+-cyan.svg)](https://reactjs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A complete, production-style Multi-Agent AI Software Engineering platform built as a **Summer School ’26 OpenAI Agents SDK Capstone Project**.

---

## 1. Project Title
**Autonomous AI Software Engineering Assistant** — An Enterprise Multi-Agent System for Autonomous Code Archaeology, Patch Synthesis, Verification, and Technical Documentation.

---

## 2. Problem Statement
Real-world software development tasks require coordinated expertise across requirements analysis, architectural analysis, patch synthesis, test execution, security review, and technical documentation. Single-prompt LLM chatbots lack:
1. **Specialized roles**: Different phases demand distinct prompts, tools, and constraints.
2. **Deterministic schemas**: Loose text outputs break automated CI/CD pipelines.
3. **Safety & HITL**: Automatic repository modifications risk destructive commits.
4. **Sandboxed test execution**: QA requires running test runners with command allowlisting.

---

## 3. Solution
This platform orchestrates **7 specialised agents** built with the official **OpenAI Agents SDK**, coordinating end-to-end software development workflows:
- **Intelligent Routing & Dynamic Delegation**
- **Human-in-the-Loop (HITL) Approval Gate**
- **Allowlisted Test Runner Sandbox**
- **Reflection & Self-Review Loop (up to 3 iterations)**
- **Lightweight Document RAG & SQLite Session Memory**

---

## 4. Key Features
- **7 Specialised Agents**: Orchestrator (EM), Requirements, Code Analysis, Coding, Testing, Code Review, and Documentation agents.
- **8 Production-Ready Tools**: GitHub Repository, GitHub Issue, GitHub PR, Code Search, Allowlisted Test Runner, File Analyzer, Patch Manager, and Web Research.
- **Human-in-the-Loop Approval**: Real-time diff review card with risk classification and Approve / Reject / Request Changes actions.
- **Pydantic Structured Outputs**: Zero guesswork; every agent produces validated Pydantic models.
- **Dual Execution Engine**: Live OpenAI LLM Runner (`gpt-4o`) + Zero-Config Offline Demo Engine.
- **Full-Stack Interface**: FastAPI async backend with Server-Sent Events (SSE) + React & Tailwind CSS Developer Dashboard.

---

## 5. Architecture Diagram

```mermaid
graph TD
    User([Developer / User]) <--> UI[React + Tailwind UI]
    UI <--> API[FastAPI Server + SSE Stream]
    API <--> Memory[(SQLite Persistent Storage)]
    API <--> RAG[Lightweight RAG Engine]
    API <--> Orch[Agent 1: Orchestrator]
    
    Orch --> ReqAgent[Agent 2: Requirements Analysis]
    Orch --> CodeAnalysisAgent[Agent 3: Code Analysis]
    Orch --> CodingAgent[Agent 4: Coding Agent]
    
    CodingAgent --> HITL{Human-in-the-Loop Gate}
    HITL -- Approved --> TestAgent[Agent 5: Testing Agent]
    HITL -- Changes Requested --> CodingAgent
    HITL -- Rejected --> Terminate[Halt & Record Decision]
    
    TestAgent --> ReviewAgent[Agent 6: Code Review Agent]
    ReviewAgent -- Issues Found (Score < 8.0) --> CodingAgent
    ReviewAgent -- Approved --> DocAgent[Agent 7: Documentation Agent]
    DocAgent --> FinalReport[Final Engineering Report]
```

---

## 6. Agent Descriptions

| Agent | Role & Responsibility | Key Tools | Output Model |
| :--- | :--- | :--- | :--- |
| **1. Orchestrator** | Coordinates pipeline, classifies tasks, enforces HITL gate, synthesizes report | SQLite Memory, Session Store | `FinalEngineeringReport` |
| **2. Requirements** | Extracts functional/non-functional criteria, complexity, and risks | GitHub Issue, Web Research | `RequirementsAnalysis` |
| **3. Code Analysis** | Inspects repository structure, AST symbols, imports, and RAG docs | GitHub Repo, Code Search, File Analyzer | `CodeAnalysis` |
| **4. Coding Agent** | Synthesizes surgical unified diffs without destructive writes | Code Search, File Analyzer, Patch Manager | `ImplementationPlan` |
| **5. Testing Agent** | Runs allowlisted test suites (`pytest`, `npm test`) & verifies coverage | Safe Test Runner, File Analyzer | `TestReport` |
| **6. Code Review** | Multi-dimensional security/style audit & quality rating (0–10) | File Analyzer, Patch Preview | `CodeReview` |
| **7. Documentation** | Generates developer implementation notes, API guides, and release notes | File Analyzer, Web Research | `DocumentationReport` |

---

## 7. Tool Descriptions

1. **GitHub Repository Tool** (`github_repo.py`): Fetches repository metadata, branch trees, and file structures.
2. **GitHub Issue Tool** (`github_issue.py`): Extracts issue descriptions, labels, and discussion comments.
3. **GitHub Pull Request Tool** (`github_pr.py`): Retrieves PR metadata, changed files, and diff details.
4. **Code Search Tool** (`code_search.py`): Searches codebase for functions, classes, keywords, or error strings.
5. **Safe Test Runner** (`test_runner.py`): Executes allowlisted test commands with subprocess timeouts and security checks.
6. **File Analyzer** (`file_analyzer.py`): Parses `.py`, `.js`, `.ts`, `.json` extracting AST symbols and syntax validation.
7. **Web Research Tool** (`web_research.py`): Queries official library docs for best practices (PyJWT, Pydantic, Pytest).
8. **Patch Manager** (`patch_manager.py`): Generates unified diffs and previews changes safely.

---

## 8. Agent Handoff Flow
Agents pass validated Pydantic models between phases. When human approval is triggered, the Orchestrator pauses the workflow until an approval event resumes execution with the Testing Agent.

---

## 9. Memory Architecture
Persistent session state is maintained in SQLite (`sessions.db`):
- `sessions`: Session metadata and project associations.
- `task_runs`: Task status, current agent, progress metrics, and final report JSON.
- `run_events`: Chronological log of all agent actions, tool calls, and payload data.
- `approval_decisions`: Audit trail of all user approvals, rejections, and feedback.

---

## 10. RAG Architecture
Lightweight documentation retriever (`backend/rag/doc_indexer.py`):
- Automatically ingests `README.md`, `CONTRIBUTING.md`, and architecture docs.
- Splits markdown by headers (`#`, `##`) into semantic chunks.
- Performs keyword and term-overlap retrieval with relevance scores.

---

## 11. Human Approval Workflow
Before any patch application or repository changes:
1. Orchestrator stops and broadcasts `approval_required` event with unified diffs.
2. The UI renders the **Approval Modal** highlighting risk level and diffs.
3. The user can **Approve**, **Reject**, or **Request Changes**.

---

## 12. Technology Stack
- **AI Agent Framework**: OpenAI Agents SDK (`agents` package)
- **Backend API**: Python 3.11+, FastAPI, Uvicorn, SSE-Starlette, Pydantic V2
- **Database**: SQLite with `aiosqlite`
- **Frontend**: React 18, Vite, Tailwind CSS, Lucide Icons
- **Testing**: Pytest, Pytest-Asyncio

---

## 13. Installation

```bash
# Clone the repository
git clone https://github.com/your-username/ai-software-engineering-assistant.git
cd ai-software-engineering-assistant

# Install Python dependencies
pip install -r requirements.txt

# Install Frontend dependencies
cd frontend
npm install
cd ..
```

---

## 14. Environment Variables
Copy `.env.example` to `.env`:

```bash
cp .env.example .env
```

Edit `.env`:
```ini
OPENAI_API_KEY=your_openai_api_key_here
GITHUB_TOKEN=your_github_token_here
DATABASE_PATH=sessions.db
ENABLE_DEMO_FALLBACK=true
```

*(Note: The system operates completely in Offline Demo Mode even if no API keys are configured).*

---

## 15. Running Locally

### Starting Backend:
```bash
python -m uvicorn backend.main:app --host 0.0.0.0 --port 8000 --reload
```

### Starting Frontend:
```bash
cd frontend
npm run dev
```

Open your browser at `http://localhost:5173`.

---

## 16. Example Usage
1. Open `http://localhost:5173`.
2. Click **"Load Capstone Demo Scenario"** to preload the JWT timezone validation bug.
3. Click **"Analyze Task & Run Agents"**.
4. Watch the live agent execution stream.
5. Review the proposed diff in the **Approval Modal** and click **"APPROVE & PROCEED"**.
6. View the completed test results, code review score, and download the **Final Engineering Report**.

---

## 17. Running Automated Tests

```bash
python -m pytest tests/ -v
```

All 14 unit and integration tests validate tool safety, Pydantic schemas, SQLite memory, RAG search, and the end-to-end agent pipeline.

---

## 18. Documentation Directory
- [`docs/architecture.md`](file:///d:/XBOX%20GAME/ai-software-engineering-assistant/docs/architecture.md): Full Mermaid architectural diagrams.
- [`docs/agent_design.md`](file:///d:/XBOX%20GAME/ai-software-engineering-assistant/docs/agent_design.md): Agent prompts, tools, and reflection loops.
- [`docs/demo_script.md`](file:///d:/XBOX%20GAME/ai-software-engineering-assistant/docs/demo_script.md): 5–10 minute live presentation guide.
- [`docs/presentation.md`](file:///d:/XBOX%20GAME/ai-software-engineering-assistant/docs/presentation.md): 12-slide Capstone presentation deck.

---

## 19. Limitations
- Subprocess test execution requires local runtime environments for languages outside Python/Node.
- Live GitHub PR creation requires a GitHub Personal Access Token with write permissions.

---

## 20. Future Improvements
- Docker containerization for isolated test execution across arbitrary languages.
- Direct GitHub Webhook integration for automated PR review triggers.

---

## 21. Capstone Attribution
Created as an **OpenAI Agents SDK Capstone Project** for Summer School ’26.
Developed with the official OpenAI Agents SDK.
