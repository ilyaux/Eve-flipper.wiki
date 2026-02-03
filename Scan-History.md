# Scan History

Save and restore previous scan results for later analysis.

## Overview

Scan History automatically saves your scan results so you can:
- Review past opportunities
- Compare price changes over time
- Resume interrupted sessions

## Accessing History

Click the **History** button in the top navigation bar to open the history panel.

## Features

### Saved Information

Each history entry includes:
- Scan type (Radius, Region, Contracts, Station)
- Timestamp
- System/parameters used
- Number of results
- Full result data

### Actions

| Action | Description |
|--------|-------------|
| **Load** | Restore scan results to the current tab |
| **Delete** | Remove a single history entry |
| **Clear Old** | Remove entries older than 24 hours |

## Storage

History is stored in the local SQLite database (`data/eve-flipper.db`) and persists between sessions.

## Tips

- Results are snapshots - prices may have changed since the scan
- Use history to track how opportunities evolve over time
- Clear old entries periodically to save disk space
