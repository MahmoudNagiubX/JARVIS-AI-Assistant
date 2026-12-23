<a id="top"></a>

<p align="center">
  <img src="docs/images/banner.webp" alt="BMO: a personal AI that runs at home, on your own machines" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/MahmoudNagiubX/JARVIS-AI-Assistant/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/MahmoudNagiubX/JARVIS-AI-Assistant/ci.yml?branch=main&style=flat-square&label=tests&logo=githubactions&logoColor=white" alt="Test status" /></a>
  <img src="https://img.shields.io/badge/language-Python%203.12-0F766E?style=flat-square&logo=python&logoColor=white" alt="language: Python 3.12" />
  <img src="https://img.shields.io/badge/API-FastAPI-0F766E?style=flat-square&logo=fastapi&logoColor=white" alt="API: FastAPI" />
  <img src="https://img.shields.io/badge/status-in%20development-0F766E?style=flat-square" alt="status: in development" />
</p>

<p align="center">
  <a href="#overview"><b>Overview</b></a> &nbsp;•&nbsp; <a href="#features"><b>Features</b></a> &nbsp;•&nbsp; <a href="#how-it-works"><b>How it works</b></a> &nbsp;•&nbsp; <a href="#getting-started"><b>Getting started</b></a> &nbsp;•&nbsp; <a href="#documentation"><b>Documentation</b></a> &nbsp;•&nbsp; <a href="#limitations"><b>Limitations</b></a>
</p>

## Overview

BMO is a personal AI system built to run at home. A small computer that is always on keeps the accounts, approvals and memory. A stronger computer with a graphics card runs the language models. No paid API is required.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/animated/system-dark.svg" />
    <img src="docs/animated/system-light.svg" alt="A request goes from a phone to the home server and the model computer. A risky tool waits until the owner approves." width="100%" />
  </picture>
</p>

> [!NOTE]
> This is work in progress. [Implementation status](docs/IMPLEMENTATION_STATUS.md) records what is finished and what has been tested on real machines.

## Features

| Feature | State |
| :--- | :--- |
| **Accounts and devices** | Built. Each device is enrolled and can be removed |
| **Conversations** | Built, text first |
| **Tool permissions** | Built. Risky tools wait for the owner, and every decision is recorded |
| **Local models** | Built, using Ollama through a replaceable gateway |
| **Windows control** | Built. A small set of allowed actions on a Windows computer |
| **Voice** | In review, not merged yet |
| **Vision and room control** | Planned |

## How it works

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#D3F1EC','primaryTextColor':'#1b1f24','primaryBorderColor':'#0F766E','lineColor':'#0F766E','edgeLabelBackground':'#ffffff'}}}%%
flowchart LR
    U[Your devices] --> S[Always-on server<br/>accounts, approvals, memory]
    S --> D[(PostgreSQL and pgvector)]
    S --> G[Computer with a graphics card<br/>language models]
    S --> A{Risky tool?}
    A -->|Owner approves| W[Tool runs]
```

If the stronger computer is off, the server keeps working and says that the models are unavailable.

## Built with

<p align="center">
  <img src="https://img.shields.io/badge/Python%203.12-0F766E?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.12" />
  <img src="https://img.shields.io/badge/FastAPI-0F766E?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/PostgreSQL-0F766E?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/pgvector-0F766E?style=for-the-badge" alt="pgvector" />
  <img src="https://img.shields.io/badge/Ollama-0F766E?style=for-the-badge&logo=ollama&logoColor=white" alt="Ollama" />
  <img src="https://img.shields.io/badge/Docker-0F766E?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/uv-0F766E?style=for-the-badge&logo=uv&logoColor=white" alt="uv" />
</p>

## Getting started

### Requirements

| What | Details |
| :--- | :--- |
| Python | 3.12 |
| uv | Install it first. The setup scripts don't download it |
| Docker | For PostgreSQL |

### Installation

```bash
git clone https://github.com/MahmoudNagiubX/JARVIS-AI-Assistant.git
cd JARVIS-AI-Assistant
uv sync --group dev --locked
cp .env.example .env
docker compose -f compose.dev.yml up -d
uv run alembic upgrade head
uv run uvicorn personal_ai_os.app:create_app --factory --host 127.0.0.1 --port 8000
```

The API and the database only listen on this computer. Keep `.env` private, and use made-up credentials for development.

<details>
<summary><b>Tests</b></summary>
<br />

```bash
uv run python scripts/check.py
```

This runs the linter, type checks, tests and repository rules, the same as CI.

</details>

## Documentation

| Document | What it covers |
| :--- | :--- |
| [Master plan](docs/MASTER_PLAN.md) | Architecture and roadmap |
| [Implementation status](docs/IMPLEMENTATION_STATUS.md) | What is built and verified |
| [Server decision](docs/adr/0007-restore-lenovo-temporary-control-plane.md) | Why a small always-on computer runs the core |
| [Agent rules](AGENTS.md) | Rules for coding agents |
| [Contributing](CONTRIBUTING.md) and [security](SECURITY.md) | How to propose changes and report problems |

The old `phase-01/lenovo-foundation` branch is kept as history and must not be merged.

## Limitations

- It is built for one owner and one home setup.
- Local models need a computer with a capable graphics card.
- The long stability checks on the server are still running, so it isn't ready to depend on.

---

<p align="center">
  Built by <a href="https://github.com/MahmoudNagiubX"><b>Mahmoud Nagiub</b></a>, Software Engineering student at the Egyptian Chinese University
  <br />
  <a href="https://github.com/MahmoudNagiubX">GitHub</a> &nbsp;•&nbsp; <a href="https://www.linkedin.com/in/mahmoudnagiubb/">LinkedIn</a> &nbsp;•&nbsp; <a href="#top">Back to top</a>
</p>
