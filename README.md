# Exile Voice

Spatial voice chat system and proximity audio protocol for The Isle game servers.

Exile Voice connects game telemetry from The Isle servers to a native C++ Mumble client plugin using a Python bridge daemon.

## Overview

Exile Voice enables 3D directional audio, dynamic distance attenuation, stereo panning, and player verification without client modding.

In-game player positions (X, Y, Z) are read by the server bridge and transmitted to Mumble clients in real time.

## Architecture

```text
+-------------------------------+
|     The Isle Game Server      |
|   (RCON Telemetry & Logs)     |
+---------------+---------------+
                |
                v  3D Coordinates (X, Y, Z)
+---------------+---------------+
|     Exile Python Bridge       |
|  - Identity Mapping           |
|  - Mumble Ice Verification    |
|  - Distance Falloff Calc      |
+---------------+---------------+
                |
                v  Custom TCP Falloff Protocol
+---------------+---------------+
|  Native C++ Mumble Plugin     |
|  - Audio Callback Interception|
|  - 3D Positional Panning      |
|  - Distance Gain Control      |
+-------------------------------+
```

The repository consists of two main components:

1. `client-plugin/` (Native C++ Mumble Plugin):
   - C++17 plugin for Mumble audio processing.
   - Applies distance attenuation and stereo panning to voice streams.
   - Includes PowerShell build scripts and installer templates.

2. `bridge/` (Python Server Bridge):
   - Python daemon for game server integration.
   - Monitors RCON/log telemetry for player positions.
   - Maps Steam IDs to Mumble sessions with optional Ice RPC verification.
   - Transmits positional updates over a custom TCP socket protocol.

## Features

- 3D Positional Audio: Audio positioning derived from in-game player positions and orientation.
- Low-Latency Socket Protocol: Custom TCP protocol for high-frequency coordinate updates (`docs/FALLOFF_PROTOCOL.md`).
- Player Verification: Mumble Ice integration to map Steam IDs and prevent impersonation.
- Out-of-Process Execution: Operates via Mumble without modifying game binaries.

## Repository Structure

```
the-isle-exile-voice/
├── bridge/                     # Python server bridge daemon
│   ├── exile_bridge/           # Core bridge package
│   ├── config.example.json     # Configuration template
│   ├── requirements.txt        # Python requirements
│   └── systemd/                # Linux systemd service unit
├── client-plugin/              # C++ Mumble plugin source
│   ├── src/                    # C++ source files
│   ├── build.ps1               # MSVC build script
│   └── installer/              # Client installer configuration
├── docs/                       # Specifications and architecture docs
│   └── FALLOFF_PROTOCOL.md     # Protocol specification
├── LICENSE                     # License file
└── README.md                   # Repository documentation
```

## Setup Guides

- Client Plugin Setup: See [client-plugin/README.md](client-plugin/README.md) for compilation and installation steps.
- Server Bridge Setup: See [bridge/README.md](bridge/README.md) for configuration and systemd deployment.

## Protocol Specification

For details on the binary TCP socket protocol between the bridge and client plugin, see [docs/FALLOFF_PROTOCOL.md](docs/FALLOFF_PROTOCOL.md).

## License

Distributed under the MIT License. See [LICENSE](LICENSE) for details. Third-party Mumble headers are covered by their respective licenses (see `THIRD_PARTY_NOTICES.md`).
