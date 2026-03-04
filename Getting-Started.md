# Getting Started

This guide covers first launch and your first scan.

## Download

Get binaries from [Releases](https://github.com/ilyaux/Eve-flipper/releases):

| Platform | File |
|----------|------|
| Windows x64 | `eve-flipper-windows-amd64.exe` |
| Linux x64 | `eve-flipper-linux-amd64` |
| Linux ARM64 | `eve-flipper-linux-arm64` |
| macOS Intel | `eve-flipper-darwin-amd64` |
| macOS Apple Silicon | `eve-flipper-darwin-arm64` |

## Run

Windows:
```cmd
eve-flipper-windows-amd64.exe
```

Linux/macOS:
```bash
chmod +x eve-flipper-*
./eve-flipper-linux-amd64
```

## First Launch

On first start EVE Flipper will:
1. load/download required SDE data,
2. create `flipper.db`,
3. start web UI at `http://127.0.0.1:13370`.

Open that URL in browser.

## First Scan (Radius Tab)

1. Enter **System** (example: `Jita`).
2. Set **Cargo Capacity**.
3. Set **Buy Radius** / **Sell Radius**.
4. Set **Min Margin** and fees.
5. Click **Scan**.

Then sort by `Profit`, `Margin`, or `Profit/Jump`.

For same-station market making use [[Station Trading]].

## Next Steps

- [[Station Trading]]
- [[Regional Trade]]
- [[Regional Trade Guide]]
- [[Route Trading]]
- [[Contract Scanner]]
- [[Scam Detection]]
- [[EVE SSO Login]]
- [[War Tracker]]

## Troubleshooting

### Port in use

```bash
eve-flipper --port 8080
```

### LAN access

```bash
eve-flipper --host 0.0.0.0
```

### ESI issues

Check ESI status: https://esi.evetech.net/status.json
