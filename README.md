# Hi, I'm ADEV333 👋

### AI Systems & Agentic Engineering Builder — MCP Infrastructure · Multi-Agent Systems · Autonomous Multimodal Tools

> I build **local-first, verifiable AI agent systems** that pair probabilistic LLM reasoning with **deterministic safety guardrails, real benchmarks, and production test suites** — shipping full-stack tools across Python, FastAPI, TypeScript/React, and the Model Context Protocol (MCP).

[Featured Projects](#-featured-flagship-projects) · [Tech Stack](#-core-tech-stack) · [Engineering Principles](#-how-i-build) · [Resumen en Español](#-resumen-en-español)

---

## Featured Flagship Projects

| Project | Domain | Architecture & Verified Engineering Results |
|---|---|---|
| [**`ai-video-studio`**](https://github.com/adev333engineer/ai-video-studio) | Autonomous AI-First NLE & Media Engine | Local-first video studio controllable via **5 live-synced surfaces** (Python SDK, JSON CLI, **MCP server**, FastAPI/WebSocket, React NLE GUI). Includes **5 composable editing skills**, **17 programmatic RGBA Motion Graphics** (Hooke's-law spring physics + particles), **7 procedural 48 kHz SFX**, SciPy BPM detection, 9 kinetic ASS subtitle presets, RTX NVENC export, and **12/12 passing E2E tests**. |
| [**`windows-agent-mcp`**](https://github.com/adev333engineer/windows-agent-mcp) | Hardened Desktop Automation & Agent Security | Benchmarked fork of `Windows-MCP` (**22 MCP tools**) adding a **Win32 fast-path (`11s → ~1s`)**, 1:1 DPI-accurate screenshot fallback, Spanish Windows support, strict `WaitFor`, and a built-in **Anti-Prompt-Injection Shield (`SecurityScan` in `5.03 ms`)** that strips hidden HTML/CSS & Unicode smuggling (`U+E0000..U+E007F`, BiDi) and quarantines untrusted DOM/GitHub content. **10/10 unit tests + 9 live experiments**. |
| [**`quant-swarm-desk`**](https://github.com/adev333engineer/quant-swarm-desk) | Multi-Agent Quantitative Trading Lab | 6-agent paper trading & historical replay workstation (`entry`, `scalper`, `hedge`, `risk`, `exit`, `news`) with **6 synchronized TradingView charts**, multi-provider LLM routing (**DeepSeek**, **NVIDIA NIM**, **Google Gemini**, `$0` Local Quant), and a deterministic **`RiskGuard` + Kill Switch**. Real Binance A/B OOS audit lifted 1H Donchian Profit Factor from **3.39 → 6.23** and Win Rate from **62.9% → 70.8%**. |
| [**`antigravity-agent-skills`**](https://github.com/adev333engineer/antigravity-agent-skills) | Reusable AI Agent Skills (`SKILL.md`) | Curated library of **8 modular, production-tested Agent Skills** packaging desktop automation hierarchies, prompt-injection defense playbooks, and specialized video/motion-graphics production workflows for Antigravity & MCP agents. |

---

## Core Tech Stack

**Languages & Frameworks**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)

**AI, Agents & Protocols**  
![MCP](https://img.shields.io/badge/Model_Context_Protocol-6E40C9?style=flat-square)
![Google Gemini](https://img.shields.io/badge/Google_Gemini_API-4285F4?style=flat-square&logo=google&logoColor=white)
![DeepSeek](https://img.shields.io/badge/DeepSeek_API-1D4ED8?style=flat-square)
![NVIDIA NIM](https://img.shields.io/badge/NVIDIA_NIM-76B900?style=flat-square&logo=nvidia&logoColor=white)
![Whisper](https://img.shields.io/badge/faster--whisper-111827?style=flat-square)

**Systems, Media & Quantitative Engineering**  
![FFmpeg](https://img.shields.io/badge/FFmpeg_%2B_NVENC-007808?style=flat-square&logo=ffmpeg&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy_%2B_SciPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Win32 UIA](https://img.shields.io/badge/Windows_UIA_%2B_Win32-0078D6?style=flat-square&logo=windows&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

---

## How I Build

- **Deterministic guardrails around probabilistic agents:** Hard-coded risk limits (`RiskGuard`), prompt-injection quarantines (`SecurityScan`), and structured schemas ensure agents stay safe and predictable.
- **Real benchmarks over demos:** Every major system includes reproducible test harnesses, latency measurements, and honest documentation of both gains and failure modes.
- **Multi-surface developer ergonomics:** Building core engines once and exposing them cleanly across SDK, CLI, MCP, REST/WebSocket, and live web UIs.

---

## Resumen en Español

Hola, soy **ADEV333** — constructor de **sistemas de IA agéntica, servidores MCP endurecidos y herramientas multimodales local-first**.

Me enfoco en combinar el razonamiento de modelos de lenguaje con **controles deterministas de seguridad, pruebas E2E y mediciones reales**:
- [**`ai-video-studio`**](https://github.com/adev333engineer/ai-video-studio): Estudio NLE autónomo con servidor MCP, 5 skills de edición combinables, 17 Motion Graphics programáticos RGBA, 7 SFX procedurales, subtítulos cinéticos y exportación RTX NVENC (`12/12` tests E2E).
- [**`windows-agent-mcp`**](https://github.com/adev333engineer/windows-agent-mcp): Servidor MCP de control de Windows optimizado con Win32 fast-path (`11s → ~1s`), precisión DPI 1:1, soporte en español y escudo anti-*prompt-injection* (`SecurityScan` en `5.03 ms`).
- [**`quant-swarm-desk`**](https://github.com/adev333engineer/quant-swarm-desk): Mesa de trading cuantitativo multi-agente (6 gráficos + 6 agentes + `RiskGuard` determinista + enrutador DeepSeek/NVIDIA NIM/Gemini/Local) con backtests A/B Out-of-Sample reales.
- [**`antigravity-agent-skills`**](https://github.com/adev333engineer/antigravity-agent-skills): Colección modular de 8 *Agent Skills* (`SKILL.md`) listas para producción.

Open to **hackathons, AI agent tooling collaborations, and systems engineering challenges**!
