# Building from Source

This page describes how to build EVE Flipper from source.

## Prerequisites

| Tool | Version | Notes |
|------|---------|-------|
| [Go](https://go.dev/dl/) | 1.25.4+ | `go.mod` currently uses Go 1.25.x |
| [Node.js](https://nodejs.org/) | 20+ | Required for frontend build |

No C compiler is required. The project uses `modernc.org/sqlite` (pure Go SQLite).

## Clone

```bash
git clone https://github.com/ilyaux/Eve-flipper.git
cd Eve-flipper
```

## Build (Single Binary)

The frontend is embedded into the Go binary.

Windows:
```powershell
.\make.ps1 build
```

Linux/macOS:
```bash
make build
```

Output:
- Windows: `build/eve-flipper.exe`
- Linux/macOS: `build/eve-flipper`

## Cross-Compile

Windows:
```powershell
.\make.ps1 cross
```

Linux/macOS:
```bash
make cross
```

Outputs in `build/`:
- `eve-flipper-windows-amd64.exe`
- `eve-flipper-linux-amd64`
- `eve-flipper-linux-arm64`
- `eve-flipper-darwin-amd64`
- `eve-flipper-darwin-arm64`

## Dev Mode (Hot Reload Frontend)

Terminal 1 (backend):
```bash
go run .
```

Terminal 2 (frontend):
```bash
cd frontend
npm install
npm run dev
```

Frontend dev server: `http://127.0.0.1:1420` (proxied to backend `127.0.0.1:13370`).

## Optional: Tauri Desktop Build (Windows)

```powershell
.\make.ps1 tauri
```

Dev mode:
```powershell
.\make.ps1 tauri-dev
```

## Commands

Linux/macOS (`Makefile`):
- `make build`
- `make run`
- `make test`
- `make cross`
- `make clean`

Windows (`make.ps1`):
- `build`, `run`, `test`, `frontend`, `cross`, `tauri`, `tauri-dev`, `clean`, `all`

## Tests

```bash
go test ./...
```

Frontend type-check:
```bash
cd frontend
npx tsc --noEmit
```

## Troubleshooting

### Port already in use

```bash
eve-flipper --port 8080
```

### Expose server to LAN

```bash
eve-flipper --host 0.0.0.0
```

### Frontend dependency issues

```bash
cd frontend
rm -rf node_modules
npm install
```

### Missing tools

- Go: https://go.dev/dl/
- Node.js: https://nodejs.org/
