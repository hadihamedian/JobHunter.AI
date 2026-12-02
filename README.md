# 🎯 JobHunter.AI

**Local-first AI career management | Deterministic ATS analysis | Agentic AI | MCP Server**

An open-source career management platform built with **.NET 10, Microsoft Agent Framework, Microsoft.Extensions.AI, and Model Context Protocol (MCP)**. JobHunter.AI combines deterministic C# algorithms with local LLMs to help job seekers evaluate job descriptions, manage applications, tailor resumes, and prepare for interviews.

[![CI](https://github.com/hadihamedian/JobHunter.AI/actions/workflows/ci.yml/badge.svg)](https://github.com/hadihamedian/JobHunter.AI/actions/workflows/ci.yml)
[![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?logo=dotnet)](https://dotnet.microsoft.com/)
[![Blazor](https://img.shields.io/badge/Blazor-WASM-512BD4?logo=blazor)](https://dotnet.microsoft.com/apps/aspnet/web-apps/blazor)
[![Microsoft.Extensions.AI](https://img.shields.io/badge/Microsoft.Extensions.AI-Tool%20Calling-512BD4?logo=dotnet)](https://learn.microsoft.com/en-us/dotnet/ai/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql)](https://www.postgresql.org/)
[![Ollama](https://img.shields.io/badge/Ollama-Local%20LLM-000000?logo=ollama)](https://ollama.com/)
[![Microsoft Agent Framework](https://img.shields.io/badge/Microsoft%20Agent%20Framework-512BD4?logo=dotnet)](https://learn.microsoft.com/en-us/agent-framework/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker)](https://www.docker.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/hadihamedian/JobHunter.AI)


---

## Overview

JobHunter.AI addresses a practical engineering challenge: how to leverage generative AI for career assistance without delegating critical validation and skill-matching decisions to a language model.

The platform takes a hybrid approach:

- **Deterministic C# logic** for skill matching, scoring inputs, structural validation, database filtering, and ID resolution.
- **Agentic AI workflows** for requirement extraction, content generation, conversational assistance, and tool selection.
- **Local LLM inference** through Ollama, allowing the built-in web application to run without a paid model API.
- **Model Context Protocol (MCP)** as an additional interface to existing backend capabilities for compatible AI clients.

The project is both a practical career management application and a reference implementation of applied AI engineering in the .NET ecosystem.

> **MCP status:** Local preview. The endpoint is opt-in and intended for native, loopback-only execution. External MCP clients may transmit returned data to their model providers.

## Screenshots

| Smart Analyze | Career Chat |
| :---: | :---: |
| ![Smart Analyze](.screenshots/Smart-Analyze.png) | ![Career Chat](.screenshots/Career-Chat.png) |

| Applications Dashboard | Resume Tailor |
| :---: | :---: |
| ![Dashboard](.screenshots/Dashboard.png) | ![Resume Tailor](.screenshots/Resume-Tailor.png) |

## Key Features

| Module | Capabilities |
|---|---|
| **Smart Analyze** | Resume-to-job-description analysis with deterministic skill checks, skill-gap detection, and model-assisted requirement extraction. |
| **Career Chat** | Conversational career assistance with tool-based access to saved career records. |
| **Applications Dashboard** | Job application tracking, AI-powered semantic search, and direct database query tools. |
| **Resume Manager** | Store, organize, and version resumes with AI-assisted recommendations. |
| **Resume Tailor** | Generative resume rewriting with automated structural parity validation. |
| **Interview Prep** | Technical and behavioral interview questions tailored to job descriptions. |
| **Interview Bank** | Searchable question repository with filters and natural-language navigation. |
| **MCP Server (local preview)** | Access saved applications, ATS analysis, and optional authorized status updates from compatible AI clients. |

## Architecture

### One backend, multiple interfaces

The Blazor web application uses REST, while compatible AI clients access selected capabilities through an opt-in MCP endpoint. Both interfaces reuse existing application logic and PostgreSQL data rather than maintaining separate backends.

```mermaid
flowchart TD
    User[Web App User] --> Web[Blazor WebAssembly]
    Web --> REST[ASP.NET Core REST API]
    Client[Compatible MCP Client] --> MCP[Streamable HTTP MCP Endpoint]
    REST --> Logic[Shared Application Logic]
    MCP --> Logic
    Logic --> Tools[Deterministic C# Tools and Services]
    Logic --> Agents[Microsoft Agent Framework]
    Agents --> AI[Microsoft.Extensions.AI]
    AI --> Ollama[Local Ollama LLM]
    Agents --> Tools
    Tools --> DB[(PostgreSQL)]
```

*Logical architecture: Nginx serves the Dockerized WASM application and proxies REST requests; MCP runs natively on the host in the current preview.*

### Hybrid AI design

| Responsibility | Implementation |
|---|---|
| Skill verification, scoring inputs, structural parity | Deterministic C# algorithms |
| Job requirement extraction and response generation | Local LLM |
| Conversational orchestration | Microsoft Agent Framework |
| Model abstraction and tool invocation | Microsoft.Extensions.AI and AIFunctionFactory |
| Data filtering and record resolution | C# tools and PostgreSQL |

The conversational layer uses `CareerAdvisorAgent` and `DataChatAgent`. Services including `AiAnalyzerService`, `ResumeTailorService`, and `InterviewBankChatService` handle application-specific workflows. Structured model responses and deterministic validation help constrain generative output; they do not guarantee error-free AI responses.

## Model Context Protocol (MCP)

The existing ASP.NET Core API exposes an opt-in, stateless Streamable HTTP endpoint at `http://localhost:5065/mcp`.

- Four read tools are available with a dedicated read credential.
- Status changes require explicit opt-in and a separate write credential.
- MCP shares PostgreSQL and the ATS analyzer with the Web App.
- Read access has been smoke-tested with MCP Inspector and VS Code/GitHub Copilot.
- Internet job search and automatic application submission are not provided.

See the [MCP setup and tool guide](docs/mcp/README.md), [security model](docs/mcp/security.md), and [release notes](docs/mcp/release-notes.md).

## Security and Privacy

- REST and enabled MCP access require local bearer credentials by default.
- MCP read and write credentials are separate; writes require explicit authorization.
- Run MCP natively on the host and keep the endpoint on loopback. Do not expose it publicly.
- The built-in web application can use local Ollama without a paid model API. External MCP clients may send returned records to their model providers.
- Store private credentials in .NET User Secrets or environment variables rather than committing them.
- The optional native Development demo mode is for isolated local use only and does not disable MCP authentication.

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | .NET 10, C#, ASP.NET Core Minimal APIs |
| Frontend | Blazor WebAssembly |
| Agent orchestration | Microsoft Agent Framework (`Microsoft.Agents.AI`) |
| AI abstraction | Microsoft.Extensions.AI (`IChatClient`, `AIFunctionFactory`) |
| AI client integration | Model Context Protocol, Streamable HTTP |
| Local inference | Ollama, OllamaSharp, `llama3.2:latest` |
| Persistence | PostgreSQL, Npgsql |
| Reverse proxy | Nginx |
| Infrastructure | Docker, Docker Compose |

---

## 🚀 Getting Started

### Option A — Docker (Web App only)

#### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) & Docker Compose
- [Ollama](https://ollama.com/download) installed **on the host machine**, with the model pulled:
  ```bash
  ollama pull llama3.2:latest
  ```

#### Run

```bash
# Clone the repository
git clone https://github.com/hadihamedian/JobHunter.AI.git
cd JobHunter.AI

# In Windows CMD, generate a new secret (Python 3 required)
python -c "import secrets; print(secrets.token_hex(32))"
set "JOBHUNTER_REST_TOKEN=REPLACE_WITH_GENERATED_TOKEN"
docker compose up --build -d
```

Open **http://localhost:5150** and enter the REST token. Keep the services on loopback; Docker MCP is not supported in this preview.

---

### Option B — Manual (without Docker)

#### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- [PostgreSQL](https://www.postgresql.org/download/)
- [Ollama](https://ollama.com/download) with `llama3.2:latest`

#### Configuration (local defaults in `JobHunter.AI.Api/appsettings.json`)

```json
{
  "Ollama": {
    "Endpoint": "http://localhost:11434",
    "Model": "llama3.2:latest"
  },
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Database=jobassistant;Username=postgres;Password=postgres"
  }
}
```

#### Run

From the repository root, create the `jobassistant` PostgreSQL database (or configure your existing database). Set private connection details through User Secrets, not committed files. Generate a fresh REST token and configure it:

```cmd
python -c "import secrets; print(secrets.token_hex(32))"
dotnet user-secrets set "RestAuth:Token" "REPLACE_WITH_GENERATED_TOKEN" --project JobHunter.AI.Api
dotnet run --project JobHunter.AI.Api --launch-profile http
```

In another terminal, from the repository root:

```cmd
dotnet run --project JobHunter.AI.Web --launch-profile http
```

Open http://localhost:5150 and enter the REST token. For optional MCP configuration, follow the [MCP guide](docs/mcp/README.md).

## Local demo workspace (optional)

For screenshots and recordings, use a separate local database. In the API's
`appsettings.Development.json`, merge these settings into the existing JSON:

```json
{
  "RestAuth": { "Enabled": false },
  "Database": { "AutoCreate": true },
  "Demo": { "SeedData": true },
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Database=jobhunter_demo;Username=postgres;Password=postgres"
  }
}
```

Use your actual local PostgreSQL credentials privately (prefer User Secrets for
passwords). User Secrets and environment variables take precedence over JSON.
Start PostgreSQL, then the native API and Web App with their `http` launch profiles.
The PostgreSQL role needs `CREATEDB` or equivalent privileges only if the database
is missing. A connection to the maintenance database `postgres` is required for
creation. Existing databases are never dropped or recreated.

Demo seeding requires a local database name ending in `_demo` and empty application,
resume, interview and status-audit tables. It inserts 30 fictional job records,
three sample resumes and 20 interview questions in one transaction. Scores are
illustrative, not computed. A seed-history marker prevents automatic reseeding after
successful insertion, even if records are later deleted. No real data is copied.

REST bypass is disabled by default and only allowed in native Development with
loopback requests and Host headers, without forwarded headers. The Web App probes
`/api/auth/session` and skips login only when the API permits an anonymous session.
MCP authentication and write protection remain independent. Do not proxy or expose
this mode. Restart the API and reload the browser after configuration changes.
Do not commit your demo credentials or use this mode for public deployment.
To return to normal use, restore the original connection string and set
`RestAuth:Enabled=true`, `Database:AutoCreate=false`, `Demo:SeedData=false`, then restart.

## 🧪 Testing

Run `dotnet build JobHunter.AI.slnx -c Release` and `dotnet test JobHunter.AI.slnx -c Release --no-build`. For the full PostgreSQL integration suite, configure the [disposable integration database](docs/mcp/README.md#automated-tests). Without it, integration tests are skipped.

- **Deterministic Tools & Regex**: Table-driven tests in `AtsEvaluationToolsTests` verifying negative lookaround token matching and domain aliases without false positives.
- **Structure Validation**: `ResumeStructureValidatorTests` ensuring markdown sections, bullet counts, and tech stacks are preserved during tailoring.
- **Conversational Agents**: `AgentTests` verifying role mapping, tool execution schemas, and JSON/plain-text fallback using a mocked `IChatClient`.
---

## 📂 Project Structure

```
JobHunter.AI/
├── JobHunter.AI.Api/            # Backend - Minimal API (.NET 10)
│   ├── Mcp/                     # MCP tools, authentication and resource limits
│   ├── Security/                # REST bearer authentication
│   ├── Models/                  # DTOs and contracts
│   ├── Tools/                  # Tools & Native Tools (Ats, Data, Interview, Career)
│   ├── Services/                # Business orchestration using IChatClient
│   ├── Dockerfile
│   └── Program.cs
│
├── JobHunter.AI.Web/            # Frontend - Blazor WASM
│   ├── Pages/                   # Applications, CareerChat, Resumes, ResumeTailor, InterviewBank
│   ├── Layout/
│   ├── Services/                # HTTP API clients
│   └── wwwroot/
│
├── docker-compose.yml           # API + Web + PostgreSQL orchestration
└── JobHunter.AI.slnx
```

---

## 📜 License

Licensed under the [MIT License](./LICENSE).

---

## 👤 Author

**Hadi Hamedian** — Senior .NET Engineer & Technical Lead  
Building distributed systems and applied AI solutions with .NET, agentic workflows, and MCP.

[GitHub](https://github.com/hadihamedian)