# Industry Jobs Guide

This is the practical guide for the **Jobs** workspace in the Industry tab.

For implementation details and API behavior, see:
- [[Industry Jobs]]

For economics/build analysis, see:
- [[Industry Analysis]]

---

## What Jobs Workspace Is For

Use Jobs workspace when you want to move from analysis to execution:
1. Create a project.
2. Build a plan (tasks/jobs/materials/blueprints).
3. Preview scheduling and caps.
4. Apply the plan.
5. Operate jobs and track progress.

---

## Prerequisites

1. Log in with ESI.
2. Pick your manufacturing system/station in Industry settings.
3. Run at least one Industry Analysis first (recommended).
4. Create a Jobs project.

Without login:
- Jobs workspace is read-only/limited and project API actions are unavailable.

---

## 5-Minute First Workflow

1. Open **Industry** tab, switch to **Jobs**.
2. In project header:
   - enter project name,
   - choose strategy (`balanced` recommended),
   - create project.
3. Go to **Planning**:
   - click `Seed Builder` (from current analysis),
   - enable `Use Visual Builder`.
4. (Optional but recommended) click `Auto-fix BP Bindings`.
5. Click `Preview Plan`.
6. Check preview summary and warnings.
7. Click `Apply Preview` (or `Apply Current`).
8. Switch to **Operations**:
   - monitor task/job boards,
   - progress statuses as work advances.

---

## Recommended Baseline Settings

For first runs:
- strategy: `balanced`
- scheduler: enabled
- slot count: `2`
- max runs/job: `200`
- max duration: `24h`
- queue status: `queued`
- replace plan rows: ON (clean overwrite while learning)
- strict BP gate: ON

---

## Planning Tab: How To Use

### Seed and edit

- `Seed Builder` creates draft rows from current analysis.
- Add/edit rows in Visual Builder:
  - Tasks
  - Jobs
  - Materials
  - Blueprints

### Keep BP bindings healthy

If strict gate is ON, tasks should have valid blueprint bindings.

Best flow:
1. sync blueprint pool from assets,
2. run `Auto-fix BP Bindings`,
3. re-run preview.

### Preview before apply

`Preview Plan` is the safety step:
- checks remapped references,
- runs scheduler split simulation,
- applies blueprint cap/gate simulation,
- returns warnings.

If preview becomes stale after edits, regenerate it before applying.

---

## Operations Tab: How To Use

### Material coverage lane

Use material board filters:
- `In Stock`
- `Need Buy`
- `Need Build`
- `Missing`

Export options:
- CSV
- multibuy text (also clipboard when supported)

### Rebalance from inventory

Use `Rebalance From Inventory` when stock changed.

Key controls:
- scope: single/all characters
- lookback days
- fallback strategy (`preserve|buy|build`)
- warehouse scope (`location_first` recommended baseline)
- station-only toggle (optional strict filtering)

### Sync blueprint pool

Use `Sync Blueprints` after:
- buying new BPO/BPC,
- moving blueprints between locations,
- switching active characters.

### Status operations

Task board:
- bulk status (`ready/active/paused/completed`)
- bulk priority
- dependency diagnostics

Jobs board:
- bulk status (`active/paused/queued/completed`)
- per-row status updates

---

## Common Scenarios

## A) Strict gate blocks apply

Symptom:
- warning about missing blueprint bindings/caps
- apply disabled (strict gate)

Fix:
1. sync blueprint pool,
2. auto-fix bindings,
3. inspect missing rows in builder,
4. preview again,
5. apply.

Emergency option:
- one-time bypass buttons exist, but use only if intentional.

## B) Scheduler creates too many chunks

Fix:
- increase `max runs/job`,
- increase `max duration hours`,
- increase slot count if you can parallelize.

## C) Too many missing materials after rebalance

Fix:
- widen lookback days,
- switch warehouse scope from `strict_location` to `location_first` or `global`,
- verify correct character scope.

## D) Parent/dependency warnings

Fix:
- use negative row refs (`-1`, `-2`) for draft task parent links,
- re-preview and confirm dependency board has no unresolved parent rows.

---

## Suggested Daily Routine

1. Sync blueprints.
2. Rebalance materials from latest inventory.
3. Preview current plan.
4. Apply.
5. Run operations board and progress statuses.
6. Re-run preview after major edits or stock changes.

---

## Related Pages

- [[Industry Jobs]]
- [[Industry Analysis]]
- [[Industry Chain Optimizer]]
