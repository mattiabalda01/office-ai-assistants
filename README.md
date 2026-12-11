# Office AI Assistants

**Private AI assistants for each office team: a local LLM, an MCP tools server written from scratch, Claude within a monthly budget, and privacy by design.**

▶️ **[Interactive demo](https://mattiabalda01.github.io/demos/office-ai-assistants/)** · 📄 **[Full case study](https://mattiabalda01.github.io/projects/office-ai-assistants.html)**

> 🇮🇹 **In breve:** piattaforma di assistenti IA per l'ufficio. Ogni area ha il suo agente con strumenti dedicati: file, documenti, presentazioni, video e Claude con budget. Gira in locale, impara con l'uso grazie alla memoria e al quaderno dell'area, e informa i colleghi su novità e AI Act.

![Demo screenshot](docs/screenshot.png)

## The problem
Colleagues were using public AI chats with no rules. Data left the office, nothing was remembered about how each team works, and costs were not controlled.

## What it does
- **Accounts bound to a team.** The admin assigns each account to a team. Agents are shared through groups, and other teams' tools are blocked on the server.
- **MCP tools per team:**
  - search team documents;
  - create Word and PowerPoint files;
  - add subtitles to videos and blur backgrounds;
  - ask Claude within a per-team budget.
- **Files page** opened from a signed personal link handed out in chat.
- **Learning with use:**
  - personal memory on the local model;
  - a team notebook of good practices that agents propose and the admin approves;
  - an "AI Coach" agent.
- **Continuous information:** admin news told once to each colleague, plus a weekly AI Act and data-safety tip.
- **One-command install** in PowerShell. Secrets, config, per-team MCP servers and the theme are generated.

## Architecture
```mermaid
flowchart LR
  U[Colleague browser] --> LC[LibreChat agents]
  LC -->|local model| OL[Ollama on office PC]
  LC -->|MCP + user id| MCP[Office tools server]
  MCP --> F[(Team files)]
  MCP --> D[Word / PowerPoint / video]
  MCP -->|monthly budget| CL[Claude API]
  MCP --> N[(Notebooks, news, profiles)]
  A[Admin page] --> N
```

## Highlights
- **Fail closed.** A damaged team mapping means no tools for anyone, never all tools for everyone.
- **HMAC-signed links with separate purposes.** Cookies are HttpOnly, CSRF is blocked with a custom header, and login attempts are limited.
- **Privacy by design:**
  - profiles without name or email;
  - anonymous aggregates with a minimum group size;
  - automatic deletion after a year.
- **Real deployment fixes.** With Docker Desktop on Windows all clients share one IP, so I replaced per-IP limits with per-user ones. The start script also restarts the app when its configuration changes.

## Numbers
| | |
|---|---|
| Automated tests | 44 |
| MCP tools server | ~3,900 lines |
| Tools for the largest team | 25 |
| Install | 1 command |

## Tools and why I chose them
| Tool | Why |
|---|---|
| **LibreChat** | Open-source chat with agents, memory, groups and MCP already built in; colleagues get a familiar interface. |
| **Ollama (local model)** | Everyday questions stay on the office PC: no data leaves, no per-message cost. |
| **Claude API with a budget** | For the hard tasks, with a monthly cap per team and per-person consent. |
| **Own MCP server (Node.js, MCP SDK, zod)** | Team permissions checked on the server; every tool input validated. |
| **docx, pptxgenjs, ffmpeg** | Real Word, PowerPoint and video output with no Office licence on the server. |
| **Docker** | LibreChat's databases and search installed together, the same on every PC. |
| **PowerShell installer** | One command generates secrets, config and per-team tools. |

## Stack
Node.js 22 · Model Context Protocol SDK · zod · LibreChat · Ollama · Claude API · Docker · MongoDB · PowerShell · docx · pptxgenjs · ffmpeg

## Code
The source code belongs to my employer and stays private; this repository is a showcase. I'm happy to walk through the code in an interview.
