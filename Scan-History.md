# Scan History

Save, browse, and restore previous scan results for later analysis.

## Overview

Scan History automatically saves every scan you run so you can:
- Review past opportunities and compare prices over time
- Resume interrupted sessions
- Load old results directly back into the active tab

## Accessing History

Click the **History** button (clock icon) in the top navigation bar to open the history panel.

## Saved Scan Types

History is saved for all scan types:

| Scan Type | Saved Data |
|-----------|------------|
| **Radius** | System, radius, items found, margins, CTS |
| **Region** | Source/target regions, items found, margins |
| **Contracts** | Region, contract details, estimated profit |
| **Station** | Station name, items found, margins, CTS |
| **Route** | Hops, total profit, route waypoints |

## Features

### Tab-Specific Previews

Each history entry shows a preview tailored to the scan type:

- **Flip / Region** — Top items with margin % and CTS score
- **Station** — Top items with margin % and daily volume
- **Contracts** — Top contracts with profit and contract type
- **Route** — Hops count, total profit, and route summary

### Search

Use the search input at the top to filter entries by system name, region, or any visible text.

### Load to Tab

Clicking **Load** on a history entry restores the corresponding tab and cached results:
1. Restore the scan parameters to the corresponding tab
2. Display the original results in the results table
3. Switch to the correct tab automatically

Supported result restore: Radius, Region, Contracts, Station, Route.

### Pagination

History loads in batches. Click **"Load More"** at the bottom to fetch the next page of results.

### Actions

| Action | Description |
|--------|-------------|
| **Load** | Restore results and parameters to the active tab |
| **Delete** | Remove a single history entry (with confirmation) |
| **Clear Old** | Remove entries older than N days (default: 7) |

### Toast Notifications

Actions provide visual feedback via toast messages:
- "Results loaded" when loading a history entry
- Error messages if loading or deleting fails

## Storage

History is stored in the local SQLite database (`flipper.db`). Tables:

| Table | Purpose |
|-------|---------|
| `scan_history` | Scan parameters, timestamp, result count |
| `flip_results` | Radius/Region scan result snapshots |
| `station_results` | Station trading result snapshots |
| `contract_results` | Contract scan result snapshots |
| `route_results` | Detailed route waypoints and hop data |

Deleting/clearing history also removes associated rows from result tables.

## Tips

- Results are **snapshots** — prices may have changed since the scan
- Use history to track how opportunities evolve over time
- Clear old entries periodically to save disk space
- Station and Route results can be loaded back for immediate review

## See Also

- [[Configuration]] — Settings and presets
- [[Station Trading]] — Station trading workflow
- [[Route Trading]] — Multi-hop route results
