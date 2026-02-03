# Building from Source

This guide explains how to compile EVE Flipper from source code.

## Prerequisites

| Tool | Version | Notes |
|------|---------|-------|
| [Go](https://go.dev/dl/) | 1.25+ | No CGO required |
| [Node.js](https://nodejs.org/) | 20+ | For frontend build |

EVE Flipper uses [modernc.org/sqlite](https://pkg.go.dev/modernc.org/sqlite) — a pure Go SQLite implementation — so no C compiler is needed.

## Clone the Repository

```bash
git clone https://github.com/ilyaux/Eve-flipper.git
cd Eve-flipper
```

## Build Options

### Single Binary (Recommended)

Build a standalone executable with the frontend embedded:

**Windows (PowerShell):**
```powershell
.\make.ps1 build
```

**Linux / macOS:**
```bash
make build
```

Output: `build/eve-flipper` (or `build/eve-flipper.exe` on Windows)

### Cross-Compile for All Platforms

Build binaries for Windows, Linux, and macOS:

**Windows:**
```powershell
.\make.ps1 cross
```

**Linux / macOS:**
```bash
make cross
```

Output files in `build/`:
- `eve-flipper-windows-amd64.exe`
- `eve-flipper-linux-amd64`
- `eve-flipper-linux-arm64`
- `eve-flipper-darwin-amd64`
- `eve-flipper-darwin-arm64`

### Development Mode

For frontend development with hot-reload, run backend and frontend separately:

**Terminal 1 — Backend:**
```bash
go run main.go
```

**Terminal 2 — Frontend:**
```bash
cd frontend
npm install
VITE_API_URL=http://127.0.0.1:13370 npm run dev
```

Open [http://localhost:1420](http://localhost:1420) for the dev server with hot-reload.

## Build Commands Reference

| Command | Description |
|---------|-------------|
| `make build` | Build single binary |
| `make run` | Build and run |
| `make test` | Run Go tests |
| `make cross` | Cross-compile all platforms |
| `make clean` | Remove build artifacts |

Windows uses `.\make.ps1` instead of `make`.

## Project Structure

```
Eve-flipper/
├── main.go                   # Entry point, embeds frontend
├── Makefile                  # Build tasks (Linux/macOS)
├── make.ps1                  # Build tasks (Windows)
├── internal/
│   ├── api/                  # HTTP handlers
│   ├── config/               # Configuration structs
│   ├── db/                   # SQLite persistence
│   ├── engine/               # Scanner, route builder
│   ├── esi/                  # ESI client
│   ├── graph/                # Pathfinding
│   └── sde/                  # SDE loader
├── frontend/
│   ├── src/                  # React source
│   ├── dist/                 # Built frontend (embedded)
│   └── vite.config.ts
└── data/                     # SDE cache (auto-downloaded)
```

## Testing

Run all tests:

```bash
go test ./...
```

Type-check frontend:

```bash
cd frontend
npx tsc --noEmit
```

## Troubleshooting

### "npm not found"

Install Node.js 20+ from [nodejs.org](https://nodejs.org/).

### "go: command not found"

Install Go 1.25+ from [go.dev](https://go.dev/dl/).

### Frontend build fails

```bash
cd frontend
rm -rf node_modules
npm install
```

### Permission denied (Linux/macOS)

```bash
chmod +x build/eve-flipper*
```

