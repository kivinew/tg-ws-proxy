# AGENTS.md — TG WS Proxy

Local MTProto proxy for Telegram Desktop that routes traffic through WebSocket connections (TLS) to bypass blocking. Features automatic DC IP detection, fallback channels (WebSocket → CfProxy → TCP), traffic logging, and a GUI configuration editor. System tray integration on Windows, macOS, and Linux.

## Project Structure
```
tg-ws-proxy/
├── Dockerfile              # Docker build (python:3.12-slim, venv, tini entrypoint)
├── pyproject.toml          # Hatchling backend, dependencies, CLI entry points
├── windows.spec            # PyInstaller spec for console-less Windows build
├── packaging/              # PyInstaller specs (windows, macos, linux) + version_info
│   ├── windows.spec
│   ├── macos.spec
│   └── linux.spec
├── proxy/                  # Core proxy logic
│   ├── __init__.py         # Package version
│   ├── bridge.py           # MTProto/TL protocol bridge + obfuscation
│   ├── balancer.py         # Upstream connection failover/load balancing
│   ├── fake_tls.py         # Fake TLS obfuscation
│   ├── raw_websocket.py    # WebSocket client transport
│   ├── tg_ws_proxy.py      # Main CLI entry point, argument parsing, server loop
│   ├── config.py           # Configuration loading/validation
│   ├── stats.py            # Connection statistics
│   └── utils.py            # Shared utilities
├── ui/                     # System tray UI (customtkinter)
│   ├── ctk_tray_ui.py      # Tray icon, menu, settings editor
│   ├── ctk_theme.py        # Theme utilities
│   └── ctk_tooltip.py      # Tooltip helper
├── utils/                  # Cross-platform helpers
│   ├── tray_common.py      # Shared tray logic across platforms
│   ├── default_config.py   # Default configuration values
│   ├── update_check.py     # GitHub release update checker
│   └── win32_theme.py      # Windows-specific theme handling
├── windows.py              # Windows tray entry point
├── macos.py                # macOS tray entry point
├── linux.py                # Linux tray entry point
├── docs/                   # Documentation
│   ├── README.md
│   ├── INDEX.md
│   ├── CfProxy.md          # Cloudflared tunnel fallback guide
│   └── Funding.md
├── dist/                   # Compiled binary releases (gitignored)
└── .venv/                  # Virtual environment (gitignored)
```

## Quick Start
```bash
# From source
uv sync
uv run tg-ws-proxy --host 127.0.0.1 --port 1443

# Tray mode (platform-specific)
uv run tg-ws-proxy-tray-win    # Windows
uv run tg-ws-proxy-tray-macos  # macOS
uv run tg-ws-proxy-tray-linux  # Linux

# Docker
docker build -t tg-ws-proxy .
docker run -d -p 1443:1443 --name tg-proxy tg-ws-proxy
```

## CLI Options
```
tg-ws-proxy [OPTIONS]
  --host HOST             Bind address (default: 127.0.0.1)
  --port PORT             Bind port (default: 1443)
  --dc-ip DC:IP           DC and IP mapping (repeatable)
  --secret SECRET         Connection secret
  --cfproxy               Enable CfProxy fallback (default: on)
  --log-level LEVEL       DEBUG, INFO, WARNING
  -v, --verbose           Verbose output
```

## Architecture
- **Core** (`proxy/`): `tg_ws_proxy.py` is the main entry that orchestrates `bridge.py` (MTProto obfuscation and protocol translation), `balancer.py` (failover between upstream transports), `fake_tls.py` (TLS obfuscation), and `raw_websocket.py` (WebSocket client transport).
- **UI** (`ui/`): Platform tray icons using `customtkinter` on Windows/Linux and `rumps` on macOS. `ctk_tray_ui.py` provides the settings editor and connection link generation.
- **Utils** (`utils/`): Shared helpers for tray lifecycle, default config, and update checking.
- **Docker**: Multi-stage build — builder installs cryptography wheel into venv, runtime copies venv + proxy package, uses tini as PID 1.

## Environment
- Python 3.10+
- uv for dependency management
- Dependencies: cryptography, Pillow, psutil, pyperclip
- Platform UI: customtkinter + pystray (Windows/Linux), rumps (macOS)
- PyInstaller for binary packaging

## Notes for Agents
- Entry points: `proxy.tg_ws_proxy:main` (CLI), `windows:main` / `macos:main` / `linux:main` (tray).
- PyInstaller specs in `packaging/` define the binary builds; `windows.spec` at root produces the console-less EXE.
- Docker entrypoint uses shell expansion to construct `--dc-ip` args from `TG_WS_PROXY_DC_IPS` env var.
- Version is dynamically read from `proxy/__init__.py` via hatchling.
