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

<br>

<div align="center">
  <img src="docs/arc.png" alt="MINITRON Diagnostic Output" width="800" style="border-radius: 8px; border: 1px solid #30363d;">
  <br>
  <em>Figure 3: FULL ARCHITECTURE.</em>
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
## 🔍 How It Works

### 1. Search Pipeline

When a name is entered into the search bar, **MINITRON** searches in the following order:

| Order | Source | Behavior |
| :---: | :--- | :--- |
| 1 | **ZTE OLT CSV** (`ZTE OLT.csv`) | Proctor CSV with OLT, Board, Port, and ONU ID mappings |
| 2 | **Selenium Worker** | Remote Chrome scraping of OLT web UI (fallback when CSV misses) |
| 3 | **CDATA FSeries OLT** | Live telnet scan + persistent state (`onu_status.json`) |
| 4 | **Billing Server (RADIUS)** | Account lookup via PHP session (`PHPSESSID`) |

**Fallback behavior:**
* If the name is **not found on any OLT database** but exists on the **billing server**:
  * If the MAC address belongs to a radio device (**Ubiquiti** or **Cambium**), a radio-specific troubleshooting response is shown.
  * Otherwise, the user is prompted to obtain the GPON serial number for manual troubleshooting.
* If the name is **not found anywhere**, the user is informed that the name doesn't exist in the system.

---

### 2. ZTE OLT Diagnostic Flow

When a name is found in the ZTE database, the following steps execute:

1. **Extract mapping** — `OLT`, `PON Type`, `Board`, `Port`, and `ONU ID` are pulled from the CSV.
2. **Reachability check** — verifies the OLT is accessible before proceeding.
3. **Async Telnet connection** — connects via `telnetlib3`, running multiple checks concurrently.

The following details are extracted from the OLT:

| Detail | Source Command |
| :--- | :--- |
| ONU Status (`Online` / `LOS` / `DyingGasp` / `Offline`) | `show gpon onu state` |
| Serial Number | `show gpon onu detail-info` |
| Optical Signal (Rx Power dBm) | `show pon power attenuation` |
| Uptime / Online Duration | `show gpon onu detail-info` |
| Last Downtime Cause | `show gpon onu detail-info` (history table) |
| Last Downtime Time | `show gpon onu detail-info` |

> **Multi-IP fallback:** Each OLT may be configured with multiple reachable endpoints (e.g., `127.0.0.1:2323`, `192.168.44.12`). The telnet client tries each in order until one connects.

---

### 3. Automated Decision Engine

The system makes automated decisions based on statistical analysis of the PON port state.

#### Port Categorization
Each ZTE GPON OLT port's ONUs are grouped into 4 categories:
* **Online** — working ONUs
* **LOS** — Loss of Signal
* **Dying Gasp** — Power failure
* **Offline** — Other offline states

The ratios of these categories are calculated as percentages rounded to the nearest `10` (e.g., `10%`, `20%`, `30%`, ..., `100%`), reducing infinite possible outputs into a manageable set.

#### Binary State Flags
Additionally, 5 flags are tracked as binary (`1` or `0`):

| Flag | Meaning | Trigger Condition |
| :--- | :--- | :--- |
| `MST` | Splitter/MST Issue | 2+ ONUs go down within the same 2-minute window |
| `MPI` | Major Port Issue | 80%+ of ONUs offline or port empty |
| `HL` | High Optical Power Loss | Average port signal below `-28 dBm` |
| `JCU` | Just Came Up | 3+ ONUs came online within 5 minutes |
| `JWD` | Just Went Down | 3+ ONUs went offline within 5 minutes |

#### The Decision Matrix
With:
* **4 categories** in 10% increments = `11` possible values each
* **5 binary flags** ($2^5 = 32$ combinations)

**Total:** ~9,512 possible scenarios are accounted for.

Each scenario maps to one of **14 possible responses** in `testo.json`, including:
* PON Port Outage
* Major Port Failure
* Splitter/MST Failure
* High Optical Power Loss (port-wide)
* Isolated ONU Issue (single client)
* General Downtime

This ensures every possible port state has a pre-determined response, detecting the nature of an outage automatically.

```text

Port Stats: 10% Online, 80% LOS, 10% Dying Gasp, 0% Offline
Flags: MST=1, MPI=1, HL=0, JCU=0, JWD=0

→ Response: "Multiple clients are down with LOS and Power Failures.
   There is a suspected MST/splitter issue with major port impact."

```


## 🛠️ Technology Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | Laravel 13, Blade, vanilla JS, `marked.js` (markdown rendering) |
| **Backend** | FastAPI 0.109+, Uvicorn, Pydantic |
| **Python Runtime** | Python 3.11+ |
| **Telnet** | `telnetlib3` (async), `asyncio` |
| **HTTP Scraping** | `requests`, BeautifulSoup4, `urllib3` |
| **Browser Automation** | Selenium 4, ChromeDriver Manager (worker) |
| **Data** | SQLite (`olt_ont_database.db`), JSON (`testo.json`, `onu_status.json`, `config.json`) |
| **Container** | Docker (base: `mazakar/megatron:minicloud`) |

```text

new_mini/
├── app/                          # Laravel application
│   ├── Http/Controllers/
│   │   ├── SearchController.php  # /, /search, /jobs/{id}
│   │   └── AdminController.php   # /admin/stats, /admin/selenium/update, etc.
│   └── Services/
│       └── MinitronApiClient.php # HTTP client to FastAPI
├── backend/                      # FastAPI backend
│   ├── app/
│   │   ├── main.py               # FastAPI app + lifespan
│   │   ├── config.py             # Config loader (multi-IP, backups, worker URL)
│   │   ├── state.py              # Module-level state (replaces st.session_state)
│   │   ├── api/
│   │   │   ├── routes_search.py  # POST /api/search, GET /api/jobs/{id}
│   │   │   ├── routes_admin.py   # /api/stats, /api/selenium/update, etc.
│   │   │   └── routes_health.py  # /api/health
│   │   ├── services/
│   │   │   ├── search_service.py # Search orchestrator (fallback chain)
│   │   │   └── job_service.py    # In-memory job tracker
│   │   └── core/
│   │       ├── telnet/
│   │       │   ├── zte.py        # connect_to_olt (GPON/EPON)
│   │       │   └── parsers.py    # State/detail/history parsers
│   │       ├── diameter.py       # Radius Manager scraping + backups
│   │       ├── cdata.py          # CDATA FSeries telnet monitor
│   │       ├── selenium/         # Selenium worker client
│   │       ├── reporting/        # format_llm_response, format_port_analysis
│   │       ├── port_analysis.py  # testo.json lookup (9,512 scenarios)
│   │       ├── radio.py          # UBNT/Cambium detection + MAC vendor
│   │       └── utils.py          # CSV search, reachability, ping, etc.
│   └── run.sh                    # uvicorn launcher
├── resources/views/              # Blade templates
│   ├── search.blade.php          # Main chat UI
│   └── partials/sidebar.blade.php
├── public/
│   ├── css/minitron.css          # Mechamaru theme
│   └── js/minitron.js            # Streaming + job polling
├── config.json                   # OLT IPs, credentials, paths
├── mac_prefixes.json             # UBNT/Cambium MAC prefixes
├── testo.json                    # Port analysis DB (9,512 scenarios)
├── olt_ont_database.db           # SQLite (Selenium scraped ONTs)
├── onu_status.json               # CDATA persistent state
├── ZTE OLT.csv                   # Proctor CSV (name → OLT/Board/Port)
├── mac_address_list.txt          # CDATA MAC → name map
├── Dockerfile                    # Multi-service container
├── docker-entrypoint-laravel.sh  # core / laravel / streamlit modes
├── start.sh                      # Dev launcher (FastAPI + Laravel)
└── requirements.txt              # Python dependencies

```


## Quick Start

### Development

```bash

# 1. Install Python deps
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# 2. Install Laravel deps
composer install
cp .env.example .env
php artisan key:generate

# 3. Start both services
./start.sh
# → FastAPI on :8001
# → Laravel on :8081


```

Open http://127.0.0.1:8081


### Docker (Production)

```bash

docker build -t minitron:latest .
docker run -d \
  -p 8501:8501 \
  -p 8001:8001 \
  -v $(pwd)/config.json:/app/new_mini/config.json:ro \
  -v $(pwd)/testo.json:/app/new_mini/testo.json:ro \
  -v $(pwd)/"ZTE OLT.csv":/app/new_mini/"ZTE OLT.csv":ro \
  minitron:latest

```


## Entrypoint Modes

The container entrypoint supports three modes:

| Mode | Command | Services Started |
| :--- | :--- | :--- |
| `core` (default) | `docker run ... minitron core` | Keepalive + API backdoor + Megatron client + FastAPI (`:8001`) + Laravel (`:8501`) |
| `laravel` | `docker run ... minitron laravel` | Laravel only (`:8501`) |
| `streamlit` | `docker run ... minitron streamlit` | Legacy Streamlit app (`:8501`) |


## Configuration

All runtime configuration lives in config.json. Key sections:


```json

{
  "olt_ips": {
    "SCHEME2 ZTE": "127.0.0.1:2323, 192.168.44.12",
    "LIMERIDGE ZTE": "127.0.0.1:2324, 192.168.34.12"
  },
  "selenium_olt_ips": {
    "127.0.0.1:8081": { "name": "Surulere OLT", "username": "admin", "password": "..." }
  },
  "cdata_olts": {
    "olt1": { "name": "New Horizon", "ip": "127.0.0.1:2341, 192.168.47.2" }
  },
  "credentials": {
    "telnet": { "username": "admin", "password": "..." },
    "selenium_olt": { "username": "admin", "password": "..." }
  },
  "cdata_credentials": { "username": "admin", "password": "..." },
  "radius_manager": {
    "username": "support",
    "password": "...",
    "url": "https://127.0.0.1:8447/radiusmanager/admin.php?cont=login"
  },
  "file_paths": {
    "port_analysis_db": "testo.json",
    "selenium_db": "olt_ont_database.db",
    "proctor_csv": "ZTE OLT.csv"
  },
  "diameter_config": {
    "base_url": "https://127.0.0.1:8447/radiusmanager/admin.php",
    "domain": "127.0.0.1:8447",
    "path": "/radiusmanager",
    "backup_urls": "https://41.79.65.47/radiusmanager/admin.php"
  },
  "selenium_settings": {
    "max_concurrent_chrome": 1,
    "poor_signal_threshold": -27,
    "port_high_loss_threshold": -28
  },
  "noc_tunnel": {
    "enabled": true,
    "servers": [
      { "tailscale_ip": "100.93.157.12", "username": "mazakar", "password": "..." }
    ]
  }
}


```


## Environment Variables

| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `MINITRON_API_URL` | `http://127.0.0.1:8001` | FastAPI backend URL (read by Laravel) |
| `PHPSESSID_FILE` | `/tmp/phpsessid.txt` | Shared file for RADIUS session refresh |
| `PHPSESSID` | — | RADIUS session cookie (takes precedence over file) |
| `MINITRON_CONFIG_DIR` | `/home/mazakar/minitron_deploy/config` | Where `api_token.txt` and `allowed_ips.txt` live |



## API Reference

The FastAPI backend exposes the following endpoints (consumed by the Laravel UI):

### Search & Jobs

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `POST` | `/api/search` | Submit a diagnostic search (returns `job_id`) |
| `GET` | `/api/jobs/{job_id}` | Poll job status + result |
| `GET` | `/api/health` | Health check |
| `GET` | `/api/stats` | System stats (Selenium DB, memory, connection health) |

### Admin

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `POST` | `/api/selenium/update` | Trigger Selenium worker update |
| `POST` | `/api/cdata/monitor` | Trigger CDATA OLT monitoring |
| `POST` | `/api/diameter/session` | Set/refresh `PHPSESSID` |


```json

{
  "query": "john_doe",
  "blocks": [
    { "type": "onu_entry", "content": "🟢 ONLINE | Signal: Good ..." },
    { "type": "network_analysis", "content": "## Network Analysis ..." },
    { "type": "port_analysis", "content": "## Port Analysis ..." }
  ],
  "state": {
    "last_cpe_ip": "10.10.10.5",
    "last_ping_reachable": true,
    "last_device_vendor": "Huawei",
    "last_onu_type": "GPON",
    "last_service_plan": "FiberMax Home Extra",
    "last_board": "1",
    "last_port": "2",
    "last_olt_name": "SCHEME2 ZTE",
    "last_client_status": "online"
  },
  "sources_tried": ["csv", "selenium", "cdata", "diameter"]
}

```


## Block Types

| Type | Rendered As |
| :--- | :--- |
| `onu_entry` | Blue-bordered diagnostic card |
| `selenium_entry` | Amber-bordered card |
| `cdata_entry` | Cyan-bordered card |
| `olt_down` | Red error card |
| `network_analysis` | Blue RADIUS info panel |
| `port_analysis` | Port health panel |
| `radio_message` | Yellow radio client warning |
| `gpon_request` | Grey "GPON serial needed" message |
| `error` | Inline error message |
| `info` | Inline info message |
| `divider` | Horizontal rule |
| `multiple_header` / `device_header` | Multi-match section headers |

---

## 🔐 API Backdoor (Legacy)

A standalone REST API server (`api_backdoor.py`) exposes MINITRON's search and management functionality over HTTP. It is still launched in `core` container mode for backward compatibility, but the Laravel UI now talks directly to FastAPI.

### Endpoints

| Method | Endpoint | Auth | Purpose |
| :--- | :--- | :---: | :--- |
| `GET` | `/health` | No | Health check |
| `GET` | `/search/{name}` | Yes | Full search pipeline |
| `GET` | `/traffic/{name}` | Yes | Single traffic snapshot (Mbps) |
| `GET` | `/traffic/stream/{name}` | Yes | 60-second live traffic stream (30 samples) |
| `GET` | `/onu/scan?username=...` | Yes | Scan devices on client's router |
| `GET` | `/onu/wifi?username=...` | Yes | Get WiFi SSID and password |
| `POST` | `/onu/wifi/change` | Yes | Change WiFi SSID/password |

### Authentication

* **Bearer token:** Auto-generated on first run and stored in `config/api_token.txt`
* **IP whitelist:** Configured via `config/allowed_ips.txt` (supports `*` for all IPs)
* **Rate limiting:** 30 requests per 60 seconds per IP

---

## 📈 Traffic Monitor

Live traffic monitoring for individual ONUs via ZTE OLT telnet.

### Features

* **Search by name:** Proctor CSV lookup to find OLT/Board/Port/ONU ID
* **Live graph:** Auto-refreshing line chart at top of page (persistent across refreshes)
* **60-second streaming:** Polls the OLT every 2 seconds for 30 samples
* **Download/Upload:** Input rate = Upload, Output rate = Download (from ONU perspective)
* **Speed limit line:** Amber horizontal line showing the service plan's maximum speed
* **Service plan detection:** Reads plan from `Home.py` session state, displays with speed limit
* **Auto-stop:** Clears old data and stops polling when a new name is searched
* **No login required:** Opens instantly when linked from `Home.py` search results


## 🔧 Access ONU

Direct access to the client's router for WiFi and WAN management.

### Supported Devices
* **Huawei HG8546M** GPON ONUs
* **ZTE F660** GPON ONUs (via `unified_router_api.py`)

### Access Conditions
The **Access ONU** button appears when:
* ✅ CPE IP is ping reachable
* ✅ CPE IP is available from Diameter
* ✅ MAC vendor is Huawei / GoodMan / Foxconn **OR** serial prefix is ZTE for GPON

### Features
* **Device scan:** List all connected devices
* **WiFi management:** View and change SSID/password
* **WAN management:** Enable/disable WAN access on ONU

### Connection
* **Selenium WebDriver** (Chrome headless) to automate the router web interface
* **HTTP connection** to CPE IP address

---

## 📡 CDATA FSeries EPON Monitor (DumbOLT)

EPON OLT monitor for CDATA devices.

### Features
* Live port scanning with ONU status and signal
* MAC address learning and name resolution
* Reboot and delete ONUs
* Persistent state tracking (`onu_status.json`)

---

## 🧠 How Decisions Are Made

The decision engine is purely statistical. By rounding port percentages to 10s and using binary flags, every possible port state maps to a known scenario. The `testo.json` file contains all **9,512 scenarios** with their corresponding human-readable responses.

No AI, no machine learning — just deterministic pattern matching against a complete decision matrix.

### Report Templates

Each diagnostic report falls into one of these categories:

| Report | Trigger |
| :--- | :--- |
| 🟢 **ONLINE (Good Signal)** | Status online, Rx ≥ -28 dBm |
| 🔴 **ONLINE (Poor Signal, isolated)** | Status online, Rx < -28 dBm, port average OK |
| 🟡 **ONLINE (Marginal, port-wide)** | Status online, Rx < -28 dBm, port average also poor |
| 🔴 **OFFLINE (LOS)** | Status offline, cause = Loss of Signal |
| 🔴 **OFFLINE (Dying Gasp)** | Status offline, cause = Power Failure |
| 🔴 **OFFLINE (Offline State)** | Status offline, other causes |
| 🔴 **PON PORT DOWN** | Zero online ONUs on port |
| 📡 **Radio Client** | MAC matches UBNT/Cambium prefix |
| 🔍 **GPON Serial Needed** | On RADIUS but no radio MAC |

---

## 🐳 Deployment Notes

### Container Services
The `core` entrypoint starts 5 services:
1. `keep_session_alive.sh` — refreshes `PHPSESSID` periodically
2. `api_backdoor.py` — legacy REST API (port `8000–8019`, auto-discovered)
3. `megatron_client.py` — MEGATRON AI client
4. **FastAPI** — `uvicorn backend.app.main:app` on `:8001`
5. **Laravel** — `php artisan serve` on `:8501` (foreground)

### PHP Version
`composer.json` requires PHP `^8.3`, but the current Dockerfile installs `php8.2-cli`. If you build the container, either:
* Bump the Dockerfile to `php8.3-*`, or
* Relax `composer.json` to `"php": "^8.2"`


## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

> **Note:** This repository is a **portfolio piece** showcasing the architecture and implementation of MINITRON. If you are interested in the full production version or would like to collaborate, please reach out to me directly.
