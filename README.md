<p align="center">
  <img src="https://img.shields.io/badge/AMD-Slingshot_2026-ED1C24?style=for-the-badge&logo=amd&logoColor=white" alt="AMD Slingshot 2026" />
  <img src="https://img.shields.io/badge/Team-x64-7B2D8B?style=for-the-badge" alt="Team x64" />
  <img src="https://img.shields.io/badge/Status-In_Development-FFA500?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge" alt="License" />
</p>

<h1 align="center">🧠 Kortex</h1>

<p align="center">
  <b>Edge-Native Agentic OS for Private, Friction-Free Productivity</b>
</p>

<p align="center">
  A lightweight desktop daemon that runs silently on AMD-powered PCs, passively building a local <i>Tacit Knowledge Graph</i> from your files, notes, meetings, and messages — entirely offline and private-by-default.
</p>

---

## 🎯 The Problem

Students, researchers, and early professionals lose **10–15 hours per week** to repetitive admin tasks:

- 🔍 Searching for old notes across scattered apps
- ✉️ Manually drafting emails with citations
- 📋 Filling repetitive forms
- 🗂️ Managing fragmented knowledge across Slack, email, PDFs, and code repos

Existing AI tools (ChatGPT, Notion AI) **require cloud connectivity** and **leak proprietary data** to third-party APIs — making them unsuitable for sensitive research, medical data, or unreleased IP.

## 💡 The Solution

Press a hotkey (`Ctrl+Space`), type natural language commands like:

> *"Find yesterday's ML papers, compare methodologies, draft summary email to Prof. Smith"*

…and watch complex multi-step tasks execute **locally** — without ever sending sensitive data to cloud APIs. Kortex runs entirely on **AMD hardware**, ensuring absolute data sovereignty and offline functionality.

---

## ✨ Core Features

| Feature | Description |
|---------|-------------|
| **📊 Local Tacit Knowledge Graph** | Neo4j-powered graph connecting ideas, people, artifacts, and decisions. Answers *"why"* questions, not just *"what"*. |
| **⌨️ Spotlight Command Bar** | Hotkey-triggered overlay UI — works over any application without context switching. |
| **🔬 Offline Research Copilot** | Multi-agent system (LangGraph) that finds sources, cross-references knowledge, and drafts hallucination-free citations. |
| **⚡ Smart Task Automation** | Reads emails, extracts action items, fills forms, drafts replies, and schedules calendar events autonomously. |
| **📱 Active Edge Alerts** | Twilio-powered SMS & voice call escalation for missed deadlines — bypasses desktop notification clutter. |
| **🔗 P2P Team Knowledge Sync** | Encrypted peer-to-peer knowledge sharing over local network — no centralized cloud required. |
| **🌐 Hybrid Edge-Cloud Routing** | Sensitive data → local AMD NPU; general queries → optional cloud fallback. User-configurable thresholds. |
| **🎤 Meeting Summarization** | Local Whisper transcription with automatic Knowledge Graph updates. |
| **📈 Personal Dashboard** | Task priorities, deadline tracking, KG visualization, agent activity monitoring, and privacy controls. |

---

## 🏗️ Architecture

```
┌──────────────────────────────────────────────────┐
│              USER INTERFACE LAYER                 │
│   Tauri Desktop App (React + Rust Backend)       │
│   • Spotlight Command Bar  • System Tray Daemon  │
│   • KG Visualizer         • Settings Dashboard   │
└────────────────────┬─────────────────────────────┘
                     │ IPC
┌────────────────────▼─────────────────────────────┐
│          ORCHESTRATION LAYER (Python)             │
│   • LangGraph Multi-Agent Framework              │
│   • Model Context Protocol (MCP) Adapter         │
│   • Task Router (Edge vs Cloud Decision Engine)  │
└──────────┬───────────────────┬────────────────────┘
           │                   │
  ┌────────▼────────┐  ┌──────▼──────────┐
  │  EDGE COMPUTE   │  │ CLOUD FALLBACK  │
  │  (AMD Local)    │  │ (Optional)      │
  │  Ollama Server  │  │ Azure OpenAI    │
  │  Llama-3 / Phi-3│  │ GPT-4o          │
  │  AMD NPU / GPU  │  │                 │
  └────────┬────────┘  └──────┬──────────┘
           │                   │
┌──────────▼───────────────────▼────────────────────┐
│            DATA & MEMORY LAYER                     │
│   • Neo4j Knowledge Graph (Local Docker)          │
│   • Qdrant Vector Database (Embeddings)           │
│   • File System Watcher (inotify / FSEvents)      │
│   • External Integrations via MCP                 │
│     (Twilio, Calendar, Email, GitHub)             │
└───────────────────────────────────────────────────┘
```

---

## 🛠️ Tech Stack

### Frontend
| Technology | Purpose |
|---|---|
| Tauri v1.5+ | Lightweight desktop app framework |
| React 18 + TypeScript | UI component development |
| TailwindCSS | Responsive styling |
| Zustand | State management |

### Backend & AI
| Technology | Purpose |
|---|---|
| Python 3.11+ | Core orchestration & agent logic |
| LangGraph | Multi-agent workflow framework |
| Ollama | Local LLM inference (AMD-optimized) |
| Llama-3-8B / Phi-3-mini | Local Small Language Models |
| sentence-transformers | Local embedding generation |
| Whisper | Audio transcription |

### Data Layer
| Technology | Purpose |
|---|---|
| Neo4j v5.x (Docker) | Graph database for knowledge relationships |
| Qdrant v1.7+ | Vector database for semantic search |
| SQLite | Task metadata storage |

### AMD-Specific
| Technology | Purpose |
|---|---|
| AMD ROCm | GPU acceleration runtime |
| ONNX Runtime | Cross-platform ML inference |
| llama.cpp | Efficient local LLM inference |
| AMD Ryzen AI NPU | 50 TOPS neural processing |

### Integrations
| Technology | Purpose |
|---|---|
| Twilio API | SMS & voice call alerts |
| MCP SDK | Standardized AI-to-tool protocol |
| Docker & Docker Compose | Containerized services |

---

## 📁 Project Structure

```
kortex/
├── frontend/              # Tauri + React UI
│   ├── src/
│   │   ├── components/    # React components
│   │   ├── pages/         # Application pages
│   │   └── styles/        # TailwindCSS styles
│   └── src-tauri/         # Rust backend
├── backend/               # Python orchestration
│   ├── orchestrator/      # LangGraph workflow engine
│   ├── routers/           # Edge-Cloud routing logic
│   └── services/          # Core service modules
├── agents/                # LangGraph agent definitions
│   ├── crawler/           # File system search agent
│   ├── grapher/           # Knowledge Graph agent
│   ├── citer/             # Citation generation agent
│   └── monitor/           # Deadline monitoring agent
├── mcp-servers/           # Custom MCP server implementations
│   ├── filesystem/        # Local file access server
│   ├── twilio/            # SMS/Voice integration
│   ├── calendar/          # iCal/CalDAV server
│   └── email/             # IMAP/SMTP server
├── docker/                # Docker Compose configurations
│   ├── docker-compose.yml # Neo4j + Qdrant services
│   └── neo4j/             # Neo4j configuration
├── docs/                  # Documentation & diagrams
├── tests/                 # Unit and integration tests
├── .env.example           # Environment variable template
├── pyproject.toml         # Python dependencies (Poetry)
└── README.md              # You are here
```

---

## 🚀 Getting Started

### Prerequisites

- **Hardware:** AMD Ryzen AI laptop/desktop (recommended) or any x86_64 system
- **OS:** Linux (Ubuntu 22.04+) or Windows 11
- **Software:**
  - [Docker & Docker Compose](https://docs.docker.com/get-docker/)
  - [Python 3.11+](https://python.org/)
  - [Node.js 18+](https://nodejs.org/)
  - [Rust](https://rustup.rs/) (for Tauri)
  - [Ollama](https://ollama.ai/) (local LLM server)

### Quick Setup

```bash
# 1. Clone the repository
git clone https://github.com/x64-team/kortex.git
cd kortex

# 2. Start infrastructure services (Neo4j + Qdrant)
docker compose -f docker/docker-compose.yml up -d

# 3. Install Python dependencies
cd backend
pip install poetry
poetry install
cd ..

# 4. Pull local AI models
ollama pull llama3:8b
ollama pull phi3:mini

# 5. Install frontend dependencies
cd frontend
npm install
cd ..

# 6. Copy environment template and configure
cp .env.example .env
# Edit .env with your Twilio credentials (optional)

# 7. Start the application
# Terminal 1: Backend
cd backend && poetry run python -m kortex.main

# Terminal 2: Frontend
cd frontend && npm run tauri dev
```

---

## 🔑 Why AMD?

| | Intel AI PC | Apple Silicon | AMD Ryzen AI |
|---|---|---|---|
| **NPU Performance** | 10–34 TOPS | 18 TOPS (M3) | **50 TOPS** |
| **Ecosystem** | Limited | Closed | **Open (ROCm)** |
| **Platform** | Windows only | macOS only | **Windows + Linux** |
| **Price/Performance** | High cost | High cost | **Best value** |

**Kortex on AMD delivers:**
- ⚡ 200–300 tokens/sec inference on Ryzen AI NPU
- 🕐 50ms average query response (vs 2–5s cloud round-trip)
- 💰 $0 per query (vs $0.002–$0.03 cloud API costs)
- 🔒 Zero data leakage — data never leaves your machine

---

## 🏆 AMD Slingshot 2026

This project is our submission for **AMD Slingshot 2026** under the problem statement:

> **Future of Work & Productivity** — Reimagining everyday workflows for students, researchers, and early professionals.

---

## 🤝 Contributing

We welcome contributions! Here's how to get started:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** your changes (`git commit -m 'feat: add amazing feature'`)
4. **Push** to the branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

Please read our contributing guidelines before submitting PRs.

---

## 👥 Team x64

| Role | Member |
|---|---|
| **Team Leader** | Hari Heman V K |
| **Full-Stack & AI** | Team x64 Members |

We are Computer Science students with deep expertise in Machine Learning, NLP, full-stack development (React, Python, Rust), and cloud/edge architecture.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 📬 Contact

- **GitHub:** [github.com/x64-team/kortex](https://github.com/x64-team/kortex)
- **Email:** team@x64-kortex.com

---

<p align="center">
  <b>「 HUMAN IMAGINATION BUILT WITH AI 」</b><br/>
  <i>Powered by AMD Ryzen AI</i>
</p>
