# Industry Jobs

Industry Jobs is the **planning + execution** workspace inside the Industry tab.

It handles:
- project planning objects (tasks, jobs, materials, blueprint pool),
- plan preview/apply,
- scheduler split/queue,
- blueprint capacity gating,
- inventory rebalance,
- operations tracking and ledger.

If you need pure economics (buy vs build analysis), see:
- [[Industry Analysis]]

If you need practical step-by-step usage, see:
- [[Industry Jobs Guide]]

---

## Workspace Model

Jobs workspace has 3 sub-tabs:
- `Guide`
- `Planning`
- `Operations`

Core entities:
- `industry_projects`
- `industry_tasks`
- `industry_jobs`
- `industry_material_plan`
- `industry_blueprint_pool`

Core statuses:
- project: `draft | planned | active | completed | archived`
- task: `planned | ready | active | paused | completed | blocked | cancelled`
- job: `planned | queued | active | paused | completed | failed | cancelled`

---

## API Surface (Auth)

Project and snapshot:
- `GET /api/auth/industry/projects`
- `POST /api/auth/industry/projects`
- `GET /api/auth/industry/projects/{projectID}/snapshot`

Plan flow:
- `POST /api/auth/industry/projects/{projectID}/plan/preview`
- `POST /api/auth/industry/projects/{projectID}/plan`

Material/blueprint sync:
- `POST /api/auth/industry/projects/{projectID}/materials/rebalance`
- `POST /api/auth/industry/projects/{projectID}/blueprints/sync`

Task and job updates:
- `PATCH /api/auth/industry/tasks/status`
- `PATCH /api/auth/industry/tasks/status/bulk`
- `PATCH /api/auth/industry/tasks/priority`
- `PATCH /api/auth/industry/tasks/priority/bulk`
- `PATCH /api/auth/industry/jobs/status`
- `PATCH /api/auth/industry/jobs/status/bulk`

Ledger:
- `GET /api/auth/industry/ledger`

---

## Plan Patch Semantics

`IndustryPlanPatch` supports:
- `replace`:
  - true: clears tasks/jobs/materials before insert/upsert
  - false: append/update behavior
- `replace_blueprints`:
  - clears blueprint pool only
- `project_status`
- `tasks`, `jobs`, `materials`, `blueprints`
- `scheduler`
- `strict_bp_bypass`

Task/job references:
- preferred for draft linking: negative row refs (`-1`, `-2`, ...)
- positive refs in append mode can be ambiguous
- backend emits warning when ambiguity is detected

---

## Preview Pipeline

`PreviewIndustryPlanForUser` does:
1. normalize patch rows,
2. synthetic task IDs for preview,
3. remap task parent refs and job task refs,
4. optional scheduler split/queue simulation,
5. optional blueprint gate/cap simulation,
6. summary + warning assembly.

Preview does not write DB rows.

Returns:
- predicted inserted counts,
- predicted jobs after split/caps,
- warnings,
- preview job schedule.

---

## Apply Pipeline

`ApplyIndustryPlanForUser` does:
1. optional replace-delete phase,
2. insert tasks,
3. remap/update parent_task_id,
4. prepare jobs (direct or derived + scheduler),
5. apply blueprint caps/gate,
6. insert jobs,
7. upsert materials,
8. upsert blueprint pool,
9. update project status,
10. commit and return summary/warnings.

Summary fields include:
- `tasks_inserted`
- `jobs_inserted`
- `materials_upserted`
- `blueprints_upserted`
- `scheduler_applied`
- `jobs_split_from`
- `jobs_planned_total`
- `warnings`

---

## Scheduler Behavior

Scheduler input:
- `enabled`
- `slot_count`
- `max_job_runs`
- `max_job_duration_seconds`
- `window_days` (capped at 30)
- `queue_status` (`queued`/`planned`)

Strategy defaults:
- conservative: 1 slot, 50 runs, 12h, `planned`
- balanced: 2 slots, 200 runs, 24h, `queued`
- aggressive: 4 slots, 400 runs, 72h, `queued`

Algorithm:
- derives jobs from tasks when scheduler is enabled and `jobs[]` is empty,
- computes dependency-ready anchors from task parent graph,
- splits jobs into chunks by run and duration caps,
- places chunks onto earliest available slot,
- respects planning horizon (`window_days`),
- defers overflow chunks beyond horizon with warning notes.

Job notes can include:
- scheduler chunk metadata,
- deferred horizon notes,
- source job index.

---

## Blueprint Gate and Capacity

Task blueprint constraints are read from task `constraints_json`:
- `blueprint_type_id`
- `blueprint_location_id`
- fallback `station_id`

Capacity rules:
- BPO row => unlimited runs
- BPC rows => capped by `available_runs`

Effects:
- strict gate (default):
  - missing required blueprint rows can block jobs
- cap mode:
  - runs can be reduced to owned capacity
  - warnings added with shortages
- bypass:
  - `strict_bp_bypass=true` disables strict gate enforcement for that apply/preview call

---

## Material Rebalance (Inventory-Aware)

Material rebalance endpoint:
- `POST /api/auth/industry/projects/{id}/materials/rebalance`

Inputs:
- `scope`: `single|all` (characters)
- `lookback_days`
- `strategy`: `preserve|buy|build`
- `warehouse_scope`: `global|location_first|strict_location`
- optional `location_ids`

Server flow:
- fetches wallet transactions (single/all chars),
- computes open positions,
- builds per-type stock pools (+location pools),
- allocates stock into required materials using warehouse rules,
- recomputes buy/build split by selected strategy,
- writes updated material plan rows.

Warehouse behavior:
- `global`: stock can be consumed from any location
- `location_first`: preferred task location first, then global fallback
- `strict_location`: only preferred location for covered stock

---

## Blueprint Pool Sync (Owned Assets)

Blueprint sync endpoint:
- `POST /api/auth/industry/projects/{id}/blueprints/sync`

Flow:
1. tries character blueprints endpoint,
2. resolves effective location via assets tree,
3. if blueprints endpoint fails, falls back to assets-based detection,
4. merges rows and applies via `replace_blueprints`.

Key details:
- `default_bpc_runs` used when BPC run info is missing
- warnings are returned for fallback/estimation paths
- rows keyed by `(blueprint_type_id, location_id, is_bpo)`

---

## Frontend Behavior

### Guide Tab

- onboarding status strip:
  - project -> plan -> preview -> apply
- quick action buttons to switch to Planning/Operations
- apply/preview actions with strict BP gate checks

### Planning Tab

- Planning actions:
  - seed plan from analysis
  - preview
  - apply preview
  - apply current
  - replace/append toggle
  - strict BP gate toggle + bypass actions
- Scheduler panel
- Dependency board:
  - roots/leaves/depth/orphans/cycles/critical path
- Preview panel:
  - summary + paged preview jobs
- Visual plan builder:
  - tasks/jobs/materials/blueprints sections
  - compact paging
  - BP binding auto-fix

### Operations Tab

- Workspace status boards:
  - task status
  - job status
  - material coverage
- Material diff board:
  - lane filters (`stock/buy/build/missing`)
  - CSV + multibuy export
  - inventory rebalance and blueprint sync controls
- Task board:
  - bulk status and priority
  - per-row priority/status controls
  - parent/depth indicators
- Jobs board:
  - bulk status controls
  - per-row status controls
  - total cost and status counters

---

## Known Limits

- Scheduler is deterministic queue splitting, not a full in-game calendar optimizer.
- Strict gate quality depends on valid blueprint constraints on tasks and current blueprint pool quality.
- Inventory rebalance depends on wallet/open-position data quality and lookback window.
- Append mode can produce ambiguous positive task refs; use negative row refs for draft links.

---

## Related Pages

- [[Industry Chain Optimizer]]
- [[Industry Analysis]]
- [[Industry Jobs Guide]]
