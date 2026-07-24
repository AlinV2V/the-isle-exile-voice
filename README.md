# 🦖 Exile Voice — Spatial Voice Chat System for The Isle

> An open-source, low-latency 3D spatial voice stack and proximity audio protocol for **The Isle** game servers, bridging **Python 3** RCON/log telemetry with a native **C++ Mumble client plugin**.

[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)
[![Language](https://img.shields.io/badge/Language-C%2B%2B17%20%7C%20Python%203.10-00599C?style=for-the-badge&logo=c%2B%2B)](https://github.com/AlinV2V/the-isle-exile-voice)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20Server-brightgreen?style=for-the-badge)](https://github.com/AlinV2V/the-isle-exile-voice)

---

## 🌟 Overview

**Exile Voice** is a specialized proximity voice integration engineered for **The Isle** servers. It enables realistic 3D directional audio, dynamic distance attenuation (falloff), stereo panning, and automatic player verification without requiring game client modding.

The system seamlessly translates in-game player positions $(x, y, z)$ into real-time audio spatialization curves through Mumble.

---

## 🏗️ System Architecture

```text
┌───────────────────────────────┐
│     The Isle Game Server      │
│   (RCON Telemetry & Logs)     │
└──────────────┬────────────────┘
               │
               ▼  3D Coordinates (X, Y, Z)
┌───────────────────────────────┐
│     Exile Python Bridge       │
│  - Identity Mapping           │
│  - Mumble Ice Verification    │
│  - 3D Distance Falloff Calc   │
└──────────────┬────────────────┘
               │
               ▼  Custom TCP Falloff Protocol
┌───────────────────────────────┐
│  Native C++ Mumble Plugin     │
│  - Audio Callback Interception│
│  - 3D Positional Panning      │
│  - Low-Latency Gain Control   │
└───────────────────────────────┘
```

The system consists of two primary modules:

1. **`client-plugin/` (Native C++ Mumble Plugin)**:
   - Built with **C++17** for high performance and minimal CPU overhead.
   - Hooks into the Mumble audio callback pipeline to apply per-listener distance attenuation and 3D spatial panning.
   - Includes custom PowerShell build scripts and automated installers.

2. **`bridge/` (Python 3 Server Telemetry Bridge)**:
   - High-throughput asynchronous Python daemon.
   - Monitors game server RCON/log outputs to track real-time player positions.
   - Handles Steam ID to Mumble session identity mapping and optional **Mumble Ice RPC** verification.
   - Streams binary TCP falloff update packets to connected clients.

---

## ✨ Features

- **🎧 True 3D Positional Audio**: Realistic spatial audio positioning based on exact player distance and orientation in the game world.
- **⚡ Low-Latency Falloff Protocol**: Lightweight custom TCP socket protocol (`docs/FALLOFF_PROTOCOL.md`) optimized for high-frequency coordinate updates.
- **🛡️ Secure Player Verification**: Integrates with Mumble Ice RPC to verify player Steam IDs and prevent impersonation.
- **🔧 Zero Client Modding**: Operates entirely out-of-process via Mumble, keeping game files unmodified and anti-cheat safe.
- **🐧 Multiplatform Backend**: Python bridge runs on Linux (systemd service included) or Windows servers.

---

## 📁 Repository Structure

```
the-isle-exile-voice/
├── bridge/                     # Python 3 Server Bridge Daemon
│   ├── exile_bridge/           # Core bridge package (RCON, Ice, Telemetry)
│   ├── config.example.json     # Configuration template
│   ├── requirements.txt        # Python dependencies
│   └── systemd/                # Linux systemd service unit
├── client-plugin/              # Native C++ Mumble Plugin
│   ├── src/                    # C++ source files (exile_voice_plugin.cpp)
│   ├── build.ps1               # Automated MSVC build script
│   └── installer/              # Client plugin installer files
├── docs/                       # Architectural & Protocol Specs
│   └── FALLOFF_PROTOCOL.md     # Binary TCP falloff protocol specification
├── LICENSE                     # MIT Open Source License
└── README.md                   # Project documentation
```

---

## 🚀 Quick Setup Guide

### 1. Client Plugin Setup (Players)
- See [client-plugin/README.md](client-plugin/README.md) for compilation and installation instructions for Mumble on Windows.

### 2. Server Bridge Setup (Server Admins)
- See [bridge/README.md](bridge/README.md) for configuring RCON credentials, player identity mapping, and systemd service setup.

---

## 📜 Protocol Specification

For full technical details on the custom socket protocol used between the Python bridge and the Mumble client plugin, refer to [docs/FALLOFF_PROTOCOL.md](docs/FALLOFF_PROTOCOL.md).

---

## 🤝 Contributing

Contributions, bug reports, and pull requests are welcome! Feel free to open an issue or submit a PR.

---

## 📜 License

Distributed under the **MIT License**. See [LICENSE](LICENSE) for details. Third-party Mumble API headers are governed by their respective upstream licenses (see `THIRD_PARTY_NOTICES.md`).
