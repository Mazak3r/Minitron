<div align="center">

# 🤖 MINITRON

**Network Diagnostic Automation Platform for ISPs**

*Turn a 15-minute manual OLT diagnostic into a 5-second automated report.*

[![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?logo=laravel&logoColor=white)](https://laravel.com)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.109+-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)](https://python.org)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)](https://docker.com)

</div>

---

## 📸 Preview

<div align="center">
  <img src="docs/opening_page.png" alt="MINITRON Opening Page" width="800" style="border-radius: 8px; border: 1px solid #30363d; margin-bottom: 20px;">
  <br>
  <em>Figure 1: The Mechamaru-themed Laravel chat interface with locked admin sidebar.</em>
</div>

<br>

<div align="center">
  <img src="docs/example_output.png" alt="MINITRON Diagnostic Output" width="800" style="border-radius: 8px; border: 1px solid #30363d;">
  <br>
  <em>Figure 2: A live diagnostic report streaming in real-time, showing signal strength, location, and Port Analysis.</em>
</div>

---

## 🚀 The Problem

When a customer calls in with **"My internet is down,"** support engineers currently have to:

1. Find the customer on the billing server (Radius Manager)
2. Check the MAC address to guess the device
3. Search the OLT CSV for their location
4. Telnet into the OLT manually
5. Run 4+ commands to check state, power, and history
6. Cross-reference the port's overall health to determine if it's a single-user issue or a whole-port outage

**This takes 10–15 minutes per call.** At 50 calls a day, that's **12 hours** wasted on manual data gathering.

## 💡 The Solution

MINITRON automates the entire pipeline. Support engineers type a name, hit enter, and within **5 seconds** receive a complete, deterministic diagnostic report telling them **exactly what to do next** — no ambiguity, no guesswork.

### ✨ Key Features

| Feature | Description |
|---------|-------------|
| **⚡ 5-Second Diagnostics** | Asynchronous telnet + FastAPI background jobs |
| **🧠 Deterministic Decision Engine** | 9,512 port scenarios → 14 precise responses via `testo.json`. No AI hallucinations. |
| **🔄 Stateless & Multi-User** | Laravel cookies + PHP 8 workers + per-job state isolation means 8+ engineers can run concurrently |
| **🎨 DeepSeek-Style Chat UI** | Streaming typewriter output, locked admin sidebar, dark Mechamaru theme |
| **📡 Multi-OLT Support** | ZTE GPON/EPON OLTs via telnet, CDATA FSeries EPON OLTs, RADIUS billing server |
| **📊 Port Analysis** | Statistical analysis of the entire PON port to detect MST/splitter failures, major port issues, and optical degradation |
| **📈 Traffic Monitor** | Real-time ONU bandwidth graphs with service-plan speed limits |
| **🔧 Access ONU** | Remote WiFi management on Huawei and ZTE ONUs via Selenium |
| **🔌 REST API** | Standalone HTTP API for automation and integrations |

---

## 🏗️ System Architecture

MINITRON uses a **decoupled Frontend/Backend** architecture.

```mermaid
flowchart LR
    subgraph Frontend ["Laravel UI (Port 8081 / 8501)"]
        direction TB
        L["Laravel 13<br/>• Blade / Mechamaru<br/>• Streaming JS<br/>• CSRF-safe sessions"]
        CS[("Cookie Sessions")]
        L --> CS
    end

    subgraph Backend ["FastAPI Backend (Port 8001)"]
        direction TB
        F["FastAPI + Uvicorn<br/>• Job System (in-memory)<br/>• Search Orchestrator<br/>• State Isolation"]
        LS[("Module State<br/>state.py")]
        F --> LS
    end

    subgraph External ["External Services"]
        direction TB
        ZTE["ZTE OLTs<br/>(telnet :23)"]
        CDATA["CDATA FSeries OLTs<br/>(telnet :23)"]
        RADIUS["Radius Manager<br/>(HTTP + PHPSESSID)"]
        WORKER["Selenium Worker<br/>(:8085)"]
        MACAPI["macvendors.com<br/>(vendor lookup)"]
    end

    L <-->|"HTTP / JSON<br/>POST /api/search<br/>GET /api/jobs/{id}"| F
    F --> ZTE
    F --> CDATA
    F --> RADIUS
    F --> WORKER
    F --> MACAPI

```

## Architecture Flow

```mermaid
sequenceDiagram
    participant U as Engineer
    participant L as Laravel (UI)
    participant F as FastAPI
    participant O as ZTE OLT (telnet)
    participant R as Radius (HTTP)
    participant S as Selenium Worker
    participant C as CDATA OLT

    U->>L: Type "john_doe" → Enter
    L->>F: POST /api/search {query}
    F-->>L: {job_id, status: "pending"}
    L-->>U: Show typing indicator
    L->>F: GET /api/jobs/{job_id} (poll 1s)

    F->>F: CSV lookup (Proctor CSV)
    alt Found in CSV
        F->>O: telnet → show gpon onu state
        F->>O: show pon power attenuation
        F->>O: show gpon onu detail-info
        F->>R: Diameter lookup (if online + good signal)
        F-->>L: {blocks: [onu_entry, network_analysis, port_analysis]}
    else Not in CSV
        F->>S: POST /scan {search_term}
        alt Found in Selenium
            S-->>F: {report, target_ont}
        else Not in Selenium
            F->>C: CDATA live scan
            alt Found in CDATA
                C-->>F: ONU data
            else Not in CDATA
                F->>R: Diameter-only path
                R-->>F: Account data or "not found"
            end
        end
    end

    F-->>L: job.status = "done"
    L-->>U: Render markdown report (streaming)
```

