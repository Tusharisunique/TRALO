# TRALO

**Ultra-Low Latency C++17 Order Matching Engine & Exchange Simulator with Real-Time WebSocket Telemetry.**

[![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?style=flat-square&logo=cplusplus&logoColor=white)](https://en.cppreference.com/w/cpp/17)
[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![WebSockets](https://img.shields.io/badge/Protocol-WebSockets-010101?style=flat-square)](https://websockets.readthedocs.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)
[![Build](https://img.shields.io/badge/Build-CMake%20%7C%20Passing-2ea44f?style=flat-square)](Backend/CMakeLists.txt)

[Overview](#overview) · [Architecture](#system-architecture) · [Key Engineering Highlights](#core-engineering--market-mechanics) · [Project Structure](#repository-structure) · [Quick Start](#prerequisites--quick-start) · [Roadmap](#performance-benchmarks--future-roadmap)

---

## Overview

![TRALO Trading Terminal](assets/demo.png)

*Live multi-symbol order book depth, real-time Chart.js taker latency and fill-rate analytics, and interactive manual order entry & bot simulation controls.*

---

## System Architecture

```mermaid
flowchart LR
    UI["Frontend Terminal (JS / Chart.js)"] <-->|"JSON over WebSockets (ws://localhost:8081)"| Bridge["WebSocket Bridge (Backend/server.py)"]
    Bridge <-->|"stdin / stdout Pipe"| Master["Master Process (exchange_main.cpp)"]
    Master --> Book["OrderBook (O(1) Price Arrays + MemoryPool)"]
    Master --> Gen["LoadGenerator (HFT / Market Maker / Retail / Sniper)"]
    Master --> Audit["FairnessAnalyzer (Latency & Fill-Rate Audit)"]
```

- **Decoupled Hot Path:** `exchange_main.cpp` routes orders from a concurrency-safe `OrderQueue` into per-symbol `OrderBook` instances (`RELIANCE`, `TCS`, `HDFC`, `INFOSYS`, `ICICIBANK`) without blocking the Python bridge.
- **Real-Time IPC Bridge:** `Backend/server.py` spawns `./build/tralo_exchange`, parses newline-delimited JSON trade/fairness events from `stdout`, routes manual UI orders to `stdin`, and broadcasts state over `ws://localhost:8081` while serving the terminal on `http://localhost:8080`.
- **Unified Telemetry Loop:** Every match triggers `FairnessAnalyzer::on_match` to compute taker order-to-match latency in nanoseconds and emit aggregated per-trader statistics.

---

## Core Engineering & Market Mechanics

- **$O(1)$ Order Book Matching:** Maps price levels onto contiguous `std::vector<PriceLevel>` arrays backed by intrusive doubly linked lists (`OrderNode` `head`/`tail` pointers), enabling constant-time order insertion, FIFO price-time priority matching, and cancellation.
- **Zero-Overhead Memory Management:** Pre-allocates `1,000,000` `OrderNode` slots at startup inside a static `MemoryPool<OrderNode, 1000000>` free-list (`std::array`), eliminating `new`/`malloc` system calls and heap fragmentation on the matching hot path.
- **Market Microstructure Simulation:** Enforces $\pm 20\%$ price-band circuit breakers around symbol base prices, models price improvement against resting liquidity, and simulates concurrent market traffic across Retail, HFT, Market Maker, and Sniper trader profiles.
- **Real-Time Fairness Auditing:** Tracks deterministic arrival-to-match timestamps in `FairnessAnalyzer`, isolating aggressive taker latency from passive book wait time to verify zero execution bias between automated bots and manual UI orders (`trader_id = 99999`).

---

## Tech Stack

| Layer | Technologies | Engineering Role |
| :--- | :--- | :--- |
| **Core Matching Engine** | C++17, CMake (`-O3 -march=native`), `MemoryPool`, Linear Price Arrays | Executes $O(1)$ limit order matching with deterministic zero-allocation node pooling |
| **Simulation & Auditing** | `std::thread`, `OrderQueue`, `FairnessAnalyzer` | Drives concurrent multi-profile bot flow and nanosecond taker latency accounting |
| **IPC & Transport Bridge** | Python 3.8+, `websockets`, `subprocess` pipes, `http.server` | Bridges C++ `stdin`/`stdout` JSON streams to browser clients over `ws://localhost:8081` |
| **Trading Terminal** | Vanilla JavaScript, HTML5, CSS3, Chart.js | Renders live order book depth, execution tape, latency charts, and order controls |

---

## Repository Structure

```text
TRALO/
├── Backend/
│   ├── CMakeLists.txt                       # Release C++17 build configuration (-O3 -march=native)
│   ├── server.py                            # Python HTTP + WebSocket bridge (ports 8080 / 8081)
│   ├── src/
│   │   └── exchange_main.cpp                # Master process wiring OrderBook, LoadGenerator, and FairnessAnalyzer
│   ├── Order Matching Engine/
│   │   ├── include/
│   │   │   ├── MemoryPool.h                 # Static O(1) free-list object pool (1M OrderNode capacity)
│   │   │   ├── OrderBook.h                  # Flat PriceLevel arrays & doubly linked list interface
│   │   │   └── Types.h                      # Core Order, OrderNode, Trade, and Side definitions
│   │   └── src/
│   │       └── OrderBook.cpp                # Price-time priority matching & best bid/ask maintenance
│   ├── Load Generator/
│   │   ├── CMakeLists.txt
│   │   ├── include/
│   │   │   ├── LoadGenerator.h              # Multi-threaded bot orchestrator
│   │   │   ├── OrderQueue.h                 # Concurrency-safe order ingestion queue
│   │   │   ├── Trader.h                     # Base trader interface
│   │   │   └── TraderProfiles.h             # Retail, HFT, Market Maker, and Sniper behaviors
│   │   └── src/
│   │       └── LoadGenerator.cpp            # Concurrent bot order generation loop
│   └── Fairness Analyzer/
│       └── include/
│           └── FairnessAnalyzer.h           # Taker latency & fill-rate tracker with TTL cleanup
├── Frontend/
│   ├── index.html                           # Trading terminal & admin dashboard layout
│   ├── app.js                               # WebSocket client, order submission, and Chart.js updates
│   ├── style.css                            # Charcoal-themed low-glare terminal styling
│   └── guide.html                           # Exchange mechanics & market microstructure glossary
├── run.sh                                   # Automated CMake build, venv setup, and server launcher
└── README.md
```

---

## Prerequisites & Quick Start

### Prerequisites

- **C++17 Compiler:** `g++` (GCC 8+) or `clang++` (Clang 10+)
- **Build Tool:** `CMake` 3.10+
- **Python:** `Python` 3.8+ with `venv` and `pip` (`websockets` installed automatically by `run.sh`)

### Build & Launch

```bash
# 1. Clone the repository
git clone https://github.com/Tusharisunique/TRALO.git
cd TRALO

# 2. (Optional) Pre-install Python WebSocket dependency manually
python3 -m venv .venv
source .venv/bin/activate
pip install websockets

# 3. Build the C++17 engine and start the exchange + terminal
bash run.sh
```

Open **http://localhost:8080** in your browser (WebSocket engine stream runs on `ws://localhost:8081`).

---

## Performance Benchmarks & Future Roadmap

### Benchmarks

| Metric | Measured Result | Measurement Conditions |
| :--- | :--- | :--- |
| **Order Match Latency (p50 / p99)** | `<!-- TBD ns -->` | `<!-- e.g., Single-symbol Release -O3 build -->` |
| **Throughput (orders/sec)** | `<!-- TBD ops/s -->` | `<!-- e.g., 4-bot profile load, stdout throttled -->` |
| **Hot-Path Heap Allocations** | `0` | Static `MemoryPool<OrderNode, 1000000>` pre-allocation |
| **Memory Footprint** | `<!-- TBD MB -->` | `<!-- e.g., 5 active OrderBooks at startup -->` |

### Roadmap

- [ ] Replace mutex-guarded `OrderQueue` with a lock-free SPSC/MPSC ring buffer on the ingestion path
- [ ] Add FIX 4.4 / SBE binary protocol adapter alongside the WebSocket JSON bridge
- [ ] Implement append-only binary event logging and deterministic market replay
- [ ] Add Google Test (`gtest`) microbenchmark & unit test suite for `OrderBook` edge cases
- [ ] Support iceberg, IOC, and FOK order types
