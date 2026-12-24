# Honor Reach Platform

## What is Honor Reach

This section is the starting point for the product definition. The rest of the architecture plan will follow from it.

## Operator cases

Source: `operator-cases/ai-prompt-20261207.md`.

Each ask will be planned at execution level, one at a time. This draft covers Task 1, the Claude chat stack for long tasks, and the Playwright codegen agent used for browser extraction tasks such as Task 2.

Upcoming asks:

1. Import OMS 箱库存 onto Lingxing
2. Combined revenue and net income dashboard
3. Freight and tax estimate tool
4. Mercado Livre funds-release workbook
5. Product analytics report

## Task 1: Import OMS 箱库存 onto Lingxing

### The ask

Download OMS 箱库存 every day and put it onto 领星, instead of sending the inventory by email.

The source note also describes a fallback: send a daily email with the 库存表 filled from the provided template `Task1-产品库存表`. After the update, the information should already be on 领星. If a required field cannot be found, ask.

OMS login and 领星 login are described as already available. The OMS URL, 领星 URL, and those credentials are not in the extracted files. The template `Task1-产品库存表` was not attached to the source document.

### Working assumption

Treat OMS as 领星 OMS, the customer portal for a 领星 WMS overseas warehouse, and treat 领星 as 领星 ERP.

This matches the wording of the ask: OMS and 领星 are named as two systems, and 领星 OMS has a dedicated 箱库存 view. 箱库存 in that system is carton inventory created when a 备货中转入库 is received and put away. It is managed by 箱类型号, not as loose SKU stock.

Confirm this assumption before building. If OMS is a different warehouse system, the extract path changes and the rest of this plan has to be rewritten around that system's export or API.

Public references used for this plan:

- 领星 OMS inventory guide: https://help.xlwms.com/d458/fcbb/082e/d832
- 领星 OMS to 领星 ERP authorization: https://help.xlwms.com/d458/aabc/b26d/9125
- 领星 ERP overseas-warehouse stock comparison: https://www.lingxing.com/help/article/OverseaStockComparison
- 领星 OMS 箱库存 API: https://apidoc-oms.xlwms.com/reference/pageboxstockusingpost
- 领星 ERP OpenAPI: https://apidoc.lingxing.com/

### Success criteria

A daily run is successful when all of the following are true:

- Every OMS warehouse in scope has a fresh 箱库存 snapshot.
- Each carton row is converted to SKU units using the carton contents.
- 领星 ERP stock for the matching overseas warehouse reflects that snapshot.
- Unmapped SKUs, missing carton contents, and quantity mismatches are listed, not silently dropped.
- The filled `Task1-产品库存表` can be produced for the same run.
- No password or API secret is written into this repository.

### What has to be confirmed first

Do these checks in the live systems before writing the importer.

1. Confirm the OMS login opens 领星 OMS, likely `https://oms.xlwms.com/`.
2. Confirm the 领星 login opens 领星 ERP.
3. In OMS, open 库存 > 箱库存 and export one day's file. Record the columns, especially warehouse, 箱类型号, carton quantity, SKU, and units per carton.
4. In ERP, open 设置 > 仓库设置 and check whether the OMS warehouse is already authorized as a 领星 WMS overseas warehouse.
5. If it is authorized, open 海外仓库存对比 and check whether carton stock is already visible. The ERP inventory API exposes `support_box` and `box_third` for warehouses that sync 箱库存.
6. Check 设置 > 业务设置 > 仓库 > 海外仓 > 自动处理. Record whether 自动调整库存差异 is on.
7. Obtain `Task1-产品库存表` and list every required column.
8. Confirm which warehouses, and whether the target figure is available cartons, total cartons, or SKU units converted from cartons.

### Execution options

Use the first option that actually satisfies the ask.

#### Option A: Use the native OMS to ERP sync

领星 ERP can authorize 领星 OMS with the OMS App Key and App Secret. After warehouse enablement and SKU pairing, ERP can pull overseas-warehouse stock about every 30 minutes. 自动调整库存差异 can then move ERP available quantity toward the warehouse quantity.

This is the preferred path if all of these are true:

- The warehouse is a 领星 WMS warehouse.
- ERP is authorized, or can be authorized, to that OMS account.
- SKU pairing is complete.
- The native sync includes the 箱库存 the team actually uses.
- The team accepts ERP's stock-comparison adjustment as the daily update.

If this path works, the custom job does not upload stock. It checks the sync, fills `Task1-产品库存表`, and reports gaps.

#### Option B: Pull OMS by API and write the snapshot into ERP

Use this if native sync is unavailable, or if it does not carry 箱库存.

OMS extract:

- Create or read the OMS App Key and App Secret from OMS 头像 > API信息.
- Call `POST https://api.xlwms.com/openapi/v1/boxStock/page`.
- Page through every warehouse in scope.
- Keep warehouse, 箱类型号, carton quantity, available quantity, locked quantity, in-transit quantity, and carton contents.

ERP write:

- Authenticate to 领星 ERP OpenAPI with App ID, App Secret, and an IP whitelist.
- Read current ERP stock with `POST /erp/sc/routing/data/local_inventory/inventoryDetails`.
- Convert OMS cartons to SKU units.
- Set ERP quantity to the OMS snapshot. Use a completed inventory check or SKU adjustment. Do not post a daily inbound order. Repeated inbound orders would add stock instead of replacing it.
- Candidate ERP write APIs: `POST /erp/sc/routing/inventoryReceipt/InventoryCheck/addOrder` and `POST /erp/sc/routing/inventoryReceipt/StorageAdjustment/addSkuAdjustmentOrder`.
- Re-read ERP stock and compare it with the OMS snapshot.

#### Option C: Browser export and import

Use this only if the APIs cannot be enabled.

- Log into OMS, open 库存 > 箱库存, export the current file.
- Transform that file into the ERP import or adjustment sheet, and into `Task1-产品库存表`.
- Log into ERP and apply the update.
- This path is slower and breaks when either site changes its screens.

#### Fallback: daily email

If the upload cannot finish, send the daily email with the filled `Task1-产品库存表` and the list of missing fields. The source ask allows this fallback. The preferred outcome is still that 领星 already holds the updated figures.

### Recommended daily run

Start with Option A verification. Build Option B only if native sync does not put 箱库存 onto ERP.

1. Load credentials from a private secret store. Do not read them from this public repository.
2. Pull the OMS 箱库存 snapshot for every warehouse in scope.
3. Save the raw snapshot with the run date.
4. Convert carton rows to SKU units: `sku_units = carton_quantity * units_per_carton`. Keep carton quantity as well, because the ask is specifically 箱库存.
5. Map each OMS SKU to the 领星 ERP SKU. Stop and report any OMS SKU with no pairing.
6. Read current ERP stock for the matching overseas warehouse.
7. If Option A is active, trigger or wait for the ERP overseas-warehouse refresh, then compare ERP stock with the OMS snapshot.
8. If Option B is active, write only the differences, using a check or adjustment document with a unique daily reference.
9. Re-read ERP stock. The run fails if any in-scope SKU still differs.
10. Fill `Task1-产品库存表` from the same snapshot.
11. Send the daily email only if the team still wants the file, or if the upload failed.
12. Write a run log: start time, warehouses, row counts, mapped SKUs, unmapped SKUs, adjustments, and the final comparison.

### Data mapping

The exact columns stay provisional until the OMS export and `Task1-产品库存表` are in hand.

| OMS 箱库存 | Use in the daily run | 领星 ERP |
| --- | --- | --- |
| Warehouse | Scope and warehouse match | Overseas warehouse `wid` |
| 箱类型号 | Carton identity | Keep in the run log and template if required |
| Carton quantity | Source 箱库存 | Convert before writing SKU stock |
| SKU and units per carton | Conversion | Paired ERP SKU |
| Available / locked / in transit | Decide which quantity is the target | Available, locked, inbound |
| Snapshot time | Freshness check | Adjustment remark |

Open mapping questions:

- Should ERP receive carton counts, SKU units, or both?
- Should locked cartons be included in the ERP quantity?
- What should happen to an ERP SKU that is missing from today's OMS snapshot: leave it, or set it to zero?
- Which cost should an adjustment use if ERP asks for one?

### Failure handling

- OMS or ERP login failure: stop the run and report which system failed.
- API auth failure: stop and report. Do not fall back to a browser login unless Option C has been approved.
- Partial page failure: do not write a partial snapshot into ERP.
- Unmapped SKU: skip that SKU, continue the rest, and list it in the report.
- ERP write failure: keep the OMS snapshot, do not retry blindly, and send the fallback email with the filled template.
- Comparison mismatch after write: mark the run failed and include the SKU-level differences.

### Build sequence

1. Confirm the working assumption and collect the missing template, warehouse list, and private credentials.
2. Export one OMS 箱库存 file and one ERP stock file. Write the mapping from those two files.
3. Check whether native ERP sync already covers 箱库存.
4. If it does, build the daily checker, template fill, and exception report.
5. If it does not, build the OMS API pull, conversion, ERP adjustment, and post-write comparison.
6. Run in report-only mode for several days before allowing ERP writes.
7. Turn on the daily schedule only after the comparison is clean.

### Open questions for Task 1

1. Is OMS 领星 OMS at `https://oms.xlwms.com/`?
2. What is the 领星 ERP login URL?
3. Which warehouses are in scope?
4. Is ERP already authorized to this OMS account?
5. Should the daily target be carton quantity or SKU units?
6. Can `Task1-产品库存表` be added to `operator-cases/`?
7. Who should receive the daily email, and is that email still required after 领星 is updated?
8. Where should OMS and ERP secrets live, given that this repository is public?

## Architecture: Claude chat and long tasks

### Purpose

A private web app where an operator can talk to Claude and hand it tasks that may run for up to 10 minutes.

The browser never calls Claude. Next.js accepts the message, stores a job, and returns at once. A Fly worker in Tokyo runs the Claude call, writes progress, and saves the reply. The UI follows that job until it finishes, fails, or is cancelled.

### Stack

| Layer | Choice | Why |
| --- | --- | --- |
| UI | React + Next.js App Router | Chat pages and API routes in one app |
| Host | Fly.io Tokyo, region `nrt` | Japan region that stays open after the 2027 Fly consolidation |
| Chat model | Claude Messages API | Streaming replies and tool use |
| Store | Fly Managed Postgres in `nrt` | Conversations, jobs, and progress events |
| Queue | Postgres `jobs` table | No Redis. Worker claims rows with `FOR UPDATE SKIP LOCKED` |

Default models:

- Short chat: `claude-sonnet-5-6`
- Long task: `claude-opus-5-6`
- Harder long task, if needed later: `claude-fable-5-2`

The Anthropic key stays on the server. It is never sent to the browser.

### Runtime shape

Two Fly process groups, same Docker image, region `nrt`:

1. `web`: Next.js. Serves the UI and the HTTP API. Target size: `shared-cpu-1x`, 1 GB.
2. `worker`: Node process. Claims jobs and calls Claude. Target size: `shared-cpu-2x`, 2 GB. Keep at least one worker running.

Tokyo compute is 1.308× the Ashburn price. Managed Postgres can also run in `nrt`.

A 10-minute Claude call must not sit inside one browser request. Fly closes idle HTTP connections, and a closed tab must not kill the task. The job lives in Postgres. The UI can reload and resume from the job id.

### Packages

Create the app with `npx create-next-app@latest`. Use TypeScript and the App Router.

Runtime:

- `next`, `react`, `react-dom`
- `@anthropic-ai/sdk`
- `pg`
- `drizzle-orm`
- `zod`

Dev:

- `typescript`, `@types/node`, `@types/react`, `@types/react-dom`
- `drizzle-kit`

Later, when browser extraction jobs are added: `playwright`.

`next.config` sets `output: "standalone"` so the Fly image stays small. Node.js 20 or later.

### Data

| Table | Holds |
| --- | --- |
| `conversations` | id, title, created_at |
| `messages` | conversation_id, role, content, created_at |
| `jobs` | id, conversation_id, status, model, kind (`chat` or `long_task`), error, cancel_requested, heartbeat_at, started_at, finished_at |
| `job_events` | job_id, seq, type (`token`, `status`, `tool`, `error`, `done`), payload |

Job status: `queued` → `running` → `succeeded` | `failed` | `cancelled`.

A worker heartbeat older than 60 seconds means the job can be claimed again, unless it already finished.

### Endpoints

All routes are Next.js route handlers. Auth is a server session cookie. Unauthenticated calls return 401.

| Method | Path | Does |
| --- | --- | --- |
| `POST` | `/api/login` | Check the operator password. Set the session cookie |
| `POST` | `/api/logout` | Clear the session |
| `GET` | `/api/conversations` | List conversations |
| `POST` | `/api/conversations` | Create a conversation |
| `GET` | `/api/conversations/:id` | Conversation plus messages |
| `POST` | `/api/conversations/:id/messages` | Save the user message, enqueue a job, return `{ jobId }` |
| `GET` | `/api/jobs/:id` | Job status, error, and final assistant text |
| `GET` | `/api/jobs/:id/events` | Server-sent events of tokens and status |
| `POST` | `/api/jobs/:id/cancel` | Set `cancel_requested` |

`POST /api/conversations/:id/messages` body:

```json
{ "content": "…", "kind": "chat" }
```

`kind` is `chat` or `long_task`. The handler returns in under a second. It does not wait for Claude.

### Data flow

Short chat and a 10-minute task use the same path.

1. Operator opens the chat page and signs in.
2. UI creates or loads a conversation.
3. Operator sends a message. UI calls `POST /api/conversations/:id/messages`.
4. Web writes the user message and a `queued` job, then returns `jobId`.
5. UI opens `GET /api/jobs/:id/events`.
6. Worker claims the job, sets `running`, and loads prior messages.
7. Worker calls Claude with `stream: true`.
8. Each text delta is appended to `job_events`. The SSE route tails those rows and pushes them to the browser.
9. If Claude asks for a tool, the worker runs the tool, writes a `tool` event, and continues the same job.
10. Worker writes the assistant message, sets `succeeded`, and emits `done`.
11. If the worker crashes, another worker reclaims the stale job. If Claude or a tool fails, the job is `failed` and the UI shows the error.
12. Cancel sets the flag. The worker stops at the next safe point and marks `cancelled`.

The SSE stream must send a byte at least every few seconds, including a heartbeat comment, so Fly does not treat the connection as idle.

### Worker rules

- Hard stop at 15 minutes. A 10-minute task needs headroom. Past that, mark `failed` with `timeout`.
- One running job per conversation. A new message waits until the current job ends.
- Check `cancel_requested` between Claude turns and tool calls.
- Write `heartbeat_at` while the job runs.
- On Playwright failure, follow the existing rule: save the error, notify the operator, stop. Do not start the agentic browser.

### Setup

Local:

1. `npx create-next-app@latest`
2. Install the packages above.
3. Run Postgres locally. Set `DATABASE_URL`.
4. Set `ANTHROPIC_API_KEY` and `OPERATOR_PASSWORD` in `.env.local`. Do not commit that file.
5. Apply the Drizzle schema.
6. Run `npm run dev` for the web app and `npm run worker` for the worker.

Fly:

1. Install `flyctl` and sign in.
2. `fly launch --region nrt`. Keep the generated `Dockerfile` and `fly.toml`.
3. Create Managed Postgres in `nrt` and attach it so Fly sets `DATABASE_URL`.
4. Set secrets: `fly secrets set ANTHROPIC_API_KEY=… OPERATOR_PASSWORD=… SESSION_SECRET=…`
5. In `fly.toml`, set `primary_region = "nrt"`, process groups `web` and `worker`, and `[http_service] processes = ["web"]`.
6. Scale: `fly scale count web=1 worker=1 --region nrt`.
7. `fly deploy`.
8. Open the `*.fly.dev` URL, sign in, send a short chat, then send a long task and confirm the job survives a page reload.

`fly.toml` sketch:

```toml
primary_region = "nrt"

[processes]
  web = "node server.js"
  worker = "node worker.js"

[http_service]
  internal_port = 3000
  force_https = true
  processes = ["web"]
```

The worker image must include `worker.js`. The standalone Next server alone is not enough.

### Secrets and limits

- `ANTHROPIC_API_KEY`, `DATABASE_URL`, `OPERATOR_PASSWORD`, and `SESSION_SECRET` live in Fly secrets.
- This public repository stores none of those values.
- The first version is single-operator. No public signup.
- Claude usage is billed by Anthropic, separate from Fly.

## Architecture: Playwright codegen agent

### Purpose

The Playwright codegen agent generates and maintains Playwright scripts for browser tasks that have no stable API, starting with 蓝鲸BI Mercado Livre data extraction for Task 2.

Its job is to turn a known business extraction into a repeatable script: log in, open the right report, locate the required fields, and extract the values. The first target flow is 交易分析 → 利润分析 on the Mercado Livre side of 蓝鲸BI.

### Required input: target data schema

The agent needs a clear target data schema before it writes or repairs a script. Without that schema it cannot tell which labels, columns, and pages matter.

For the Task 2 Mercado Livre extract, the schema is the net-income field set:

| Field | Meaning | Known 蓝鲸BI location |
| --- | --- | --- |
| 销售额 | Sales / revenue | 利润分析 summary and product table; also 店铺报表 and 订单管理 |
| 退款金额 | Refund amount | 利润分析 product table; 订单管理 |
| 采购成本 | Purchase cost | 利润分析; unit costs maintained in 配置 → 成本管理 |
| 头程物流费 | First-leg freight | 利润分析; unit costs maintained in 成本管理 |
| 平台佣金 | Platform commission | 利润分析; 订单管理 |
| 平台物流费 | Platform logistics fee | 利润分析; 订单管理 |
| 广告费 | Advertising fee | 利润分析 其他成本 |
| 额外费用 | Extra fee, treated as overseas-warehouse cost in the Task 2 formula | 利润分析; unit costs maintained in 成本管理 |
| 其他费用 | Other fee, treated as sales tax in the Task 2 formula | 利润分析; shop ratios in 成本管理 → 其他费用占比 |

The schema should also name the site, shop scope, date range, currency, grain (shop, product, or order), and any related fields the extract must keep, such as 实际销售额, 实际销量, 税费, and 净利润.

The agent uses this schema to decide what to search for on the page, what counts as a successful extract, and what a failing script missed.

### Two-layer cascade

The runtime is a two-layer cascade that shares one session store.

1. Fast path: run the current Playwright script for a known flow. This is the default daily path for a stable page such as 蓝鲸BI 利润分析.
2. Agentic path: an agentic browser runner, either browser-use or computer-use, can re-derive selectors, navigation, and field locations from the live page and the target schema. This path runs only when the user chooses it. A Playwright error does not start it automatically.

The shared session store keeps cookies, local storage, the current URL, and the last successful page state. The fast path and the agentic path both read and write that store, so a later agentic run does not log in again unless the session has expired.

### Default execution strategy

The default is to run the fast Playwright path, even though it is less resilient than an agentic browse. If a Playwright run errors, do not hand off to the agentic browser. Notify the user that an error occurred, then stop. The user decides what to do next.

### Codegen and self-healing

When an agentic run succeeds, the codegen agent records:

- The selectors and navigation steps that worked
- The extracted values, checked against the target schema
- The page URL, site, shop scope, and date range

It then emits or updates a Playwright script for that flow.

When a Playwright run fails, the agent keeps the error trace: missing selector, timeout, unexpected page, empty table, or schema mismatch. It notifies the user and stops. If the user later asks for a repair, the agent can patch the existing script from that trace and from a successful agentic run. It does not rewrite the whole script unless the flow itself has changed.

Over time this can move the suite toward self-healing tests, but only after the user decides to recover or repair a failed run.

### Boundaries

- Credentials stay in a private secret store. They are not written into generated scripts or into this public repository.
- An agentic run may read pages and extract values. It does not change costs, bind shops, or submit business updates unless a later task explicitly requires that.
- A script is not promoted until the extracted fields match the target schema.
