# Honor Reach Platform

## What is Honor Reach

This section is the starting point for the product definition. The rest of the architecture plan will follow from it.

## Operator cases

Source: `operator-cases/ai-prompt-20261207.md`.

Each ask will be planned at execution level, one at a time. This draft covers Task 1, two Cursor-like Claude chat options, the Playwright codegen agent used for browser extraction tasks such as Task 2, and a Playwright viewer in the Next.js app.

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

1. Load credentials from Fly secrets or another private secret store. Do not read them from this public repository.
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
7. Turn on the daily schedule only after the comparison is clean. Supabase Cron starts the run. The chosen chat host does the extract and the ERP update.

### Open questions for Task 1

1. Is OMS 领星 OMS at `https://oms.xlwms.com/`?
2. What is the 领星 ERP login URL?
3. Which warehouses are in scope?
4. Is ERP already authorized to this OMS account?
5. Should the daily target be carton quantity or SKU units?
6. Can `Task1-产品库存表` be added to `operator-cases/`?
7. Who should receive the daily email, and is that email still required after 领星 is updated?
8. Where should OMS and ERP secrets live, given that this repository is public? Option A stores runtime secrets on Fly. Option B stores them on Vercel.

## Chat architecture choices

Two options are written below. Neither is selected yet.

- Option A: Fly runs the Next.js app and the long jobs. Supabase holds auth, chats, and other data.
- Option B: Vercel Pro runs the Next.js app. Supabase holds auth, chats, and other data. A partial reply is saved to Supabase every 30 seconds. After a reload, the page shows that saved text and the operator refreshes later.

## Architecture option A: Fly and Supabase

### Purpose

A private chat app that feels like Cursor: natural streaming chat, plus Claude working through a complicated task with tools.

This first version copies the chat-and-agent loop. It does not copy the full Cursor editor, file tree, or terminal UI.

The design goal is the least code that still does both jobs. Fly Tokyo hosts the Next.js app and runs every long job. Supabase Tokyo holds auth, users, chats, and the rest of the app data. The browser signs in with Supabase. Chat prompts go to Fly. Fly calls Claude and streams the reply back.

### Split

| Piece | Where |
| --- | --- |
| Chat UI, APIs, Claude calls, long jobs | Fly Tokyo, region `nrt` |
| Auth, users, chats, other data | Supabase Tokyo, region `ap-northeast-1` |
| Viewing rows, cron, Auth and database logs | Supabase dashboard |
| Long-run process logs | Fly |
| Playwright screenshots | Supabase Storage |

Fly runs the app. Supabase stores the data and handles login. Put both in Tokyo so a Fly write to Supabase stays in the same region.

### Stack

| Layer | Choice | Why |
| --- | --- | --- |
| UI | assistant-ui | Ready chat thread: streaming, markdown, stop, retry, tool display |
| Stream client | Vercel AI SDK `useChat` | Reads the Fly stream and tracks status, errors, and abort |
| Auth | Supabase Auth | Login, sessions, and the user list in the Supabase dashboard |
| Server | Next.js App Router on Fly | One app for pages and `/api/chat` |
| Model | Claude via `@ai-sdk/anthropic` | Direct Anthropic calls from Fly. No Vercel host required |
| Agent loop | AI SDK `streamText` + tools | Claude can call tools across several steps |
| Store | Supabase Postgres and Storage in Tokyo | Users, chats, messages, extracts, run logs, and Playwright screenshots |
| Schedule | Supabase Cron | Starts the daily extract. Fly runs the long work |
| Host | Fly.io Tokyo, region `nrt` | Japan region that stays open after the 2027 Fly consolidation |

Default model: `claude-opus-5-6` for chat and complicated tasks. Use `claude-sonnet-5-6` only if a cheaper fast path is needed later.

The Anthropic key and the Supabase service role key stay on Fly. The browser never calls Claude. The browser uses the Supabase anon key only for Auth.

### Why this is the simple shape

- One Fly process. No worker, no job queue, no Redis in v1.
- assistant-ui renders the chat. Do not hand-build token rendering.
- AI SDK owns the stream format, tool parts, errors, and stop.
- Complicated tasks are the same chat turn, with tools and a step limit.
- Supabase Auth and the dashboard cover login, row viewing, cron, and Auth logs.
- Chats live in Supabase next to the user who owns them.

Closing the tab does not stop the run. The Claude call lives on the Fly machine, not in the browser. The browser only watches the stream. If the tab closes, Fly keeps going, saves progress to Supabase, and the finished reply is there on reload.

Do not pass the browser request abort signal into `streamText`. A disconnect is not a cancel. Only the Stop button cancels the run.

If the Fly machine itself restarts mid-run, that in-memory run stops. Saved messages up to the last write remain.

### Runtime

One Fly web machine in `nrt`. Target size: `shared-cpu-2x`, 2 GB, so a tool-using run has room.

Tokyo compute is 1.308× the Ashburn price. Create the Supabase project in `ap-northeast-1`.

A complicated task may take up to 10 minutes. Keep the `/api/chat` stream open for that run. Set `streamText` `timeout.totalMs` to 15 minutes. Raise Fly `idle_timeout` so a quiet stretch does not drop the connection. Tokens and tool events keep the stream alive.

### Packages

Create the app with `npx create-next-app@latest`. Use TypeScript and the App Router.

```bash
npm install ai @ai-sdk/react @ai-sdk/anthropic @assistant-ui/react @assistant-ui/ai-sdk @supabase/supabase-js @supabase/ssr zod
npm install -D typescript @types/node @types/react @types/react-dom
```

Later, when browser extraction is added: `playwright` 1.59 or later, so `page.screencast` is available.

`next.config` sets `output: "standalone"`. Node.js 20 or later.

Scaffold the chat UI with `npx assistant-ui@latest init`.

### Data

Create these tables in the Supabase project. Use the dashboard SQL editor or a SQL migration. Turn on row-level security so a signed-in user can read only their own chats. Fly writes with the service role key.

| Table | Holds |
| --- | --- |
| `chats` | id, user_id, title, status (`idle`, `running`, `error`), created_at, updated_at |
| `messages` | chat_id, AI SDK `UIMessage` JSON, created_at |
| `job_runs` | id, user_id, task name, status, result or error, current_url, latest_screenshot_path, started_at, finished_at |

`user_id` matches the Supabase Auth user. Extracts, reports, and other app data also live in Supabase, so they can be opened in the dashboard. Playwright screenshots go in a private Supabase Storage bucket. `job_runs.latest_screenshot_path` points at the newest image for that run.

Save messages as the turn runs, including partial text and tool parts. On reload, load those messages into assistant-ui. If the run is still going, the UI polls `GET /api/chats/:id` until the turn finishes.

### Endpoints

The browser signs in and out with Supabase Auth. Fly chat routes check the Supabase session. Unauthenticated calls return 401.

| Method | Path | Does |
| --- | --- | --- |
| `GET` | `/api/chats` | List the signed-in user's threads |
| `POST` | `/api/chats` | Create a thread for that user |
| `GET` | `/api/chats/:id` | Load saved messages |
| `POST` | `/api/chat` | Accept the prompt, start the Claude run on Fly, stream the reply |
| `POST` | `/api/chat/stop` | Cancel the active run for a thread |
| `POST` | `/api/jobs/daily-inventory` | Accept the cron call, start the Task 1 run on Fly, return at once |
| `GET` | `/api/jobs/:id/view` | Return the current URL and latest Playwright screenshot for that run |
| `GET` | `/api/jobs/:id/screencast` | Stream live Playwright frames to the open viewer panel |

`POST /api/chat` is the AI SDK chat route. It receives the thread id and messages, starts `streamText` on the server, and returns `toUIMessageStreamResponse()`. The run is owned by Fly. Closing the browser stream does not abort it.

`POST /api/jobs/daily-inventory` checks `CRON_SECRET`. Supabase Cron calls it. The handler starts the job and returns. It does not wait for the extract to finish.

### Data flow

1. Operator signs in with Supabase Auth and opens a thread.
2. UI loads saved messages from `GET /api/chats/:id`. Fly reads them from Supabase.
3. Operator sends a prompt. assistant-ui posts to `/api/chat` on Fly.
4. Fly checks the Supabase session, loads the thread, starts Claude with the tool set, and streams UI message parts back.
5. assistant-ui renders text as it arrives, and renders tool calls as they run.
6. If Claude calls a tool, Fly runs it and continues the same turn until Claude stops or hits the step limit.
7. Fly writes progress to Supabase while the turn runs.
8. If the tab closes, Fly keeps the run going and finishes the save.
9. On reload, the UI loads the saved thread. If the run is still active, it polls until the reply is complete.
10. Stop calls `/api/chat/stop` and aborts the Fly run. An error sets chat status to `error` and the UI shows a retry.

### Daily extract

Task 1 is the daily OMS 箱库存 pull and 领星 update.

1. Supabase Cron fires on the schedule.
2. It calls `POST /api/jobs/daily-inventory` on Fly and returns.
3. Fly runs the extract. If a site has no stable API, it uses the Playwright path.
4. If Playwright is running, Fly saves a screenshot and the current URL after each action, and can stream live frames to the open viewer panel.
5. Fly saves the result, or the error, in `job_runs` on Supabase.
6. If the run fails, keep the failure screenshot, notify the operator, and stop.

Supabase Cron starts the job. Fly runs the long work. A hosted Supabase Edge Function stops at 150 seconds on the free plan and 400 seconds on paid plans, and it has no browser. Keep each cron job itself short: call Fly, then exit.

### Tools for complicated tasks

Start with a small server tool set. Add tools only when a task needs them.

- Read saved operator-case files and planning notes
- Look up a stored extract or report in Supabase
- Run a named operator task later, such as a 蓝鲸BI extract

Use `stopWhen: isStepCount(20)` so a tool loop cannot run forever. A Playwright tool follows the existing rule: on failure, save the error, notify the operator, and stop. Do not start the agentic browser.

### Setup

Local:

1. `npx create-next-app@latest`
2. Install the packages above and run `npx assistant-ui@latest init`.
3. Create a Supabase project in Tokyo. Enable Auth. Create the tables above.
4. Set `ANTHROPIC_API_KEY`, `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, and `CRON_SECRET` in `.env.local`. Do not commit that file.
5. Run `npm run dev`. Sign in, send a short chat, then a tool-using task. Close the tab mid-run and confirm the reply is saved in Supabase after reload.

Fly and Supabase:

1. Install `flyctl` and sign in.
2. `fly launch --region nrt`. Keep the generated `Dockerfile` and `fly.toml`.
3. Set secrets: `fly secrets set ANTHROPIC_API_KEY=… SUPABASE_SERVICE_ROLE_KEY=… CRON_SECRET=…`
4. Set the public Supabase URL and anon key as Fly env vars.
5. In `fly.toml`, set `primary_region = "nrt"` and raise `[http_service.http_options] idle_timeout`.
6. `fly deploy`.
7. In Supabase Cron, schedule the daily call to the Fly job endpoint. Store the cron secret in Supabase Vault.
8. Open the `*.fly.dev` URL and confirm sign-in, a streamed chat, and a multi-step tool task. Close the tab during a long run and confirm Fly finishes and the reply is in Supabase.

`fly.toml` sketch:

```toml
primary_region = "nrt"

[http_service]
  internal_port = 3000
  force_https = true

  [http_service.http_options]
    idle_timeout = 900
```

### Secrets and limits

- `ANTHROPIC_API_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, and `CRON_SECRET` live in Fly secrets.
- `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` are public client values. The service role key stays on the server.
- This public repository stores none of those values.
- Supabase Auth owns signup and login. The first version can still limit access to the operator accounts you create.
- Claude usage is billed by Anthropic, separate from Fly and Supabase.
- A closed tab does not cancel a run. A Fly machine restart does.
- Supabase logs cover Auth, Postgres, and Supabase APIs. The Claude run itself is in Fly logs.

## Architecture option B: Vercel Pro and Supabase

### Purpose

Same chat goal as option A: natural streaming chat, plus Claude working through a complicated task with tools.

This is the more common Next.js shape. Vercel Pro hosts the app in Tokyo. Supabase Tokyo holds auth, users, chats, and the rest of the app data. While the tab stays open, the reply streams. If the operator reloads or closes the tab, the run keeps going and saves partial text to Supabase. The page does not poll. It shows the last saved reply and a note that this view is not streaming. The operator refreshes later.

### Split

| Piece | Where |
| --- | --- |
| Chat UI and API routes | Vercel Pro, Tokyo `hnd1` |
| Auth, users, chats, partial replies, other data | Supabase Tokyo, region `ap-northeast-1` |
| Viewing rows, cron, Auth and database logs | Supabase dashboard |
| Long agent runs that must survive a deploy or crash | Vercel Workflows |
| Daily Playwright extract | Vercel Sandbox |
| Playwright screenshots | Supabase Storage |

Vercel runs the app. Supabase stores the data and handles login. Put the Vercel functions and Supabase in Tokyo.

### Stack

| Layer | Choice | Why |
| --- | --- | --- |
| UI | assistant-ui | Ready chat thread: streaming, markdown, stop, retry, tool display |
| Stream client | Vercel AI SDK `useChat` | Reads the live stream while the tab stays open |
| Auth | Supabase Auth | Login, sessions, and the user list in the Supabase dashboard |
| Server | Next.js App Router on Vercel Pro | One app for pages and `/api/chat` |
| Model | Claude via `@ai-sdk/anthropic` | Direct Anthropic calls from the Vercel route |
| Agent loop | AI SDK `streamText` + tools | Claude can call tools across several steps |
| Store | Supabase Postgres and Storage in Tokyo | Users, chats, partial and finished messages, extracts, run logs, and Playwright screenshots |
| Durable runs | Vercel Workflows + `WorkflowAgent` | A run can survive a deploy, a crash, or a wait between steps |
| Browser jobs | Vercel Sandbox | Playwright needs a real browser. A normal Vercel function is a poor fit |
| Schedule | Supabase Cron | Starts the daily extract. Sandbox or a workflow runs the long work |
| Host | Vercel Pro, region `hnd1` | Tokyo functions, and Pro is required for a turn longer than 5 minutes |

Default model: `claude-opus-5-6` for chat and complicated tasks. Use `claude-sonnet-5-6` only if a cheaper fast path is needed later.

The Anthropic key and the Supabase service role key stay on Vercel. The browser never calls Claude. The browser uses the Supabase anon key only for Auth.

### Why this option

- This is the usual Next.js + Supabase chat stack.
- Vercel Pro can keep one function open for up to 800 seconds, about 13 minutes. That covers a 10-minute turn.
- A 30-minute function limit exists in beta on Pro.
- Hobby stops at 300 seconds, so Hobby cannot cover a 10-minute turn.
- Closing the tab does not cancel generation. The server keeps the run going with Next.js `after()`.
- Partial replies are saved to Supabase every 30 seconds, and also when a tool call finishes or the turn ends.
- After a reload, the page shows the last saved reply and a note that this view is not streaming. The operator refreshes later. There is no polling and no Redis.
- Only the Stop button cancels the run.

A single function still dies at its `maxDuration`. Use Workflows when a task must survive a deploy or continue past one function. Each workflow step still has to finish inside the function limit. The workflow run itself has no overall time limit.

Do not pass the browser request abort signal into `streamText`. Leave Vercel `supportsCancellation` off for the chat route. A disconnect is not a cancel.

### Runtime

Deploy the Next.js app to Vercel Pro. Set the chat route to Tokyo and raise `maxDuration` to 800.

```ts
export const maxDuration = 800;
```

Keep the stream alive with Next.js `after()`. While the tab stays open, the reply streams. The server writes the partial assistant message to Supabase every 30 seconds, when a tool call finishes, and when the turn ends.

A complicated task may take up to 10 minutes. If a turn needs more than one function lifetime, start a Workflow instead of holding one request open.

### Packages

Create the app with `npx create-next-app@latest`. Use TypeScript and the App Router.

```bash
npm install ai @ai-sdk/react @ai-sdk/anthropic @assistant-ui/react @assistant-ui/ai-sdk @supabase/supabase-js @supabase/ssr zod
npm install -D typescript @types/node @types/react @types/react-dom
```

Later, for durable agent runs: `workflow @ai-sdk/workflow`.

Later, for browser extraction: `@vercel/sandbox` and `playwright` 1.59 or later.

Scaffold the chat UI with `npx assistant-ui@latest init`.

### Data

Use the same Supabase tables and Storage bucket as option A: `chats`, `messages`, `job_runs`, and private Playwright screenshots.

Save the partial assistant message in `messages` as the turn runs. Update that same row every 30 seconds, when a tool call finishes, and when the turn ends. On reload, load those saved messages. If the chat status is still `running`, show the last saved reply and a note that this view is not streaming. The operator refreshes later to see newer saved text.

Turn on row-level security so a signed-in user can read only their own chats. The Vercel route writes with the service role key.

### Endpoints

The browser signs in and out with Supabase Auth. Chat routes check the Supabase session. Unauthenticated calls return 401.

| Method | Path | Does |
| --- | --- | --- |
| `GET` | `/api/chats` | List the signed-in user's threads |
| `POST` | `/api/chats` | Create a thread for that user |
| `GET` | `/api/chats/:id` | Load saved messages |
| `POST` | `/api/chat` | Accept the prompt, start Claude, stream the reply, and save partial text to Supabase |
| `POST` | `/api/chat/stop` | Cancel the active run for a thread |
| `POST` | `/api/jobs/daily-inventory` | Accept the cron call, start the Task 1 run, return at once |
| `GET` | `/api/jobs/:id/view` | Return the current URL and latest Playwright screenshot saved for that run |

`POST /api/chat` starts `streamText` and returns the UI message stream. `after()` keeps the function alive after the browser disconnects, so the run can finish and keep saving to Supabase.

`POST /api/jobs/daily-inventory` checks `CRON_SECRET`. Supabase Cron calls it. The handler starts the job and returns.

### Data flow

1. Operator signs in with Supabase Auth and opens a thread.
2. UI loads saved messages from `GET /api/chats/:id`.
3. If the chat is still `running`, show the last saved reply and a note that this view is not streaming. Do not poll. The operator refreshes later.
4. Operator sends a prompt. assistant-ui posts to `/api/chat` on Vercel.
5. Vercel checks the Supabase session, starts Claude, and streams UI message parts back.
6. assistant-ui renders text as it arrives, and renders tool calls as they run.
7. Vercel writes the partial reply to Supabase every 30 seconds, when a tool call finishes, and when the turn ends.
8. If the tab closes, Vercel keeps the function going with `after()` until the turn finishes or `maxDuration` is reached.
9. On reload, the UI loads the saved thread. If the run is still going, it shows the non-streaming note.
10. Stop calls `/api/chat/stop` and cancels the run.

### Daily extract

Task 1 is the daily OMS 箱库存 pull and 领星 update.

1. Supabase Cron fires on the schedule.
2. It calls `POST /api/jobs/daily-inventory` on Vercel with `pg_net`.
3. Vercel checks `CRON_SECRET`, starts a Sandbox session or a Workflow, and returns at once.
4. Supabase disconnects after that short call. The job keeps running on Vercel.
5. If a site has no stable API, the Sandbox job uses the Playwright path.
6. If Playwright is running, Sandbox saves a screenshot and the current URL to Supabase after each action.
7. The job writes progress to Supabase every 30 seconds, and saves the result or the error in `job_runs` when it finishes.
8. If the run fails, keep the failure screenshot, notify the operator, and stop.

`pg_net` times out quickly. The docs default is 2 seconds, and newer `pg_net` defaults to 5 seconds unless `timeout_milliseconds` is raised. The Vercel route must answer before that timeout. If the route waited for the whole extract, `pg_net` would drop the call and the cron side would treat it as failed.

A normal Vercel function is a poor place for Playwright, because Chromium is large. A normal function also stops at 800 seconds on Pro. Sandbox can run a browser session for up to 24 hours on Pro. Keep the cron call itself short: start the job, then exit. After Supabase disconnects, the Sandbox job continues.

### Tools for complicated tasks

Start with the same small server tool set as option A.

- Read saved operator-case files and planning notes
- Look up a stored extract or report in Supabase
- Run a named operator task later, such as a 蓝鲸BI extract

Use `stopWhen: isStepCount(20)` so a tool loop cannot run forever. A Playwright tool follows the existing rule: on failure, save the error, notify the operator, and stop. Do not start the agentic browser.

### Setup

Local:

1. `npx create-next-app@latest`
2. Install the packages above and run `npx assistant-ui@latest init`.
3. Create a Supabase project in Tokyo. Enable Auth. Create the tables.
4. Set `ANTHROPIC_API_KEY`, `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, and `CRON_SECRET` in `.env.local`. Do not commit that file.
5. Run `npm run dev`. Sign in, send a short chat, then a tool-using task. Close the tab mid-run, reload, and confirm the page shows the last saved reply, the non-streaming note, and the finished reply after a later refresh.

Vercel and Supabase:

1. Create a Vercel Pro project and connect the repo.
2. Set the function region to `hnd1`.
3. Set the chat route `maxDuration` to 800.
4. Add the same secrets and public Supabase values in the Vercel project settings.
5. Deploy.
6. In Supabase Cron, schedule the daily call to the Vercel job endpoint. Store the cron secret in Supabase Vault. Confirm the endpoint returns before the `pg_net` timeout, and that the job keeps running after Supabase disconnects.
7. Open the Vercel URL and confirm sign-in, a streamed chat, a reload during a long run that shows the non-streaming note, and a multi-step tool task.

### Secrets and limits

- `ANTHROPIC_API_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, and `CRON_SECRET` live in Vercel environment variables.
- `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` are public client values. The service role key stays on the server.
- This public repository stores none of those values.
- Supabase Auth owns signup and login. The first version can still limit access to the operator accounts you create.
- Claude usage is billed by Anthropic. Vercel Pro, Sandbox, and Workflows are billed separately from Supabase.
- A closed tab does not cancel a run. The run still stops if the function hits `maxDuration`, unless the work was started as a Workflow or a Sandbox session.
- A reload during a run shows the last reply saved to Supabase. That view is not streaming. The operator refreshes later.
- Supabase logs cover Auth, Postgres, and Supabase APIs. The Claude run itself is in Vercel logs.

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

The default is to run the fast Playwright path, even though it is less resilient than an agentic browse. If a Playwright run errors, do not hand off to the agentic browser. Notify the user that an error occurred, then stop. The user decides what to do next. While that Playwright run is going, the Next.js app can show the current page, as described in Playwright viewing.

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

## Architecture: Playwright viewing

### Purpose

The Next.js app can show what a Playwright run is doing. Headless Chromium still renders the page, so the operator can watch that page even though no desktop window is open on the server.

This first version covers Playwright only. Viewing an agentic browser run can come later.

### What the operator sees

A side panel next to the chat, or on the job page, shows:

- The current page URL
- The latest screenshot of that page
- The run status: running, finished, or failed

The panel is watch-only. It does not send clicks or typing back into the Playwright page.

### Capture

After each Playwright action, save a JPEG screenshot and the current URL. Write the image to the private Supabase Storage bucket, and update `job_runs.current_url` and `job_runs.latest_screenshot_path`.

If the run fails, keep the screenshot from the failed step. That image is the first thing the operator should see with the error.

Playwright 1.59 or later can also record a trace or a video for a later replay. Keep that as an optional debug artifact. The operator panel itself uses the saved screenshots.

### Live view while the tab stays open

Option A: Fly runs Playwright on the same machine as the Next.js app. While the operator's tab stays open, Fly can stream live frames with `page.screencast.start({ onFrame })` through `GET /api/jobs/:id/screencast`. The panel draws those JPEG frames as they arrive.

Option B: Playwright runs in Vercel Sandbox, not in the Next.js function. Sandbox writes a screenshot to Supabase after each action. While a chat turn is still streaming, the tool progress can include the latest screenshot URL. After a reload, or for a cron job with no chat stream, the page shows the last saved screenshot and the current URL. The operator refreshes later. There is no polling. A live frame stream out of Sandbox can come later if step screenshots are not enough.

### Reload and finished runs

On reload, load `GET /api/jobs/:id/view` and show the last saved screenshot and URL. If the run has finished, that last image stays available with the run result. The operator does not need the original browser session to review what the page looked like.

### Access

- Only the signed-in operator who owns the run can open its screenshots.
- Screenshots can contain shop data and a logged-in page. Keep the Storage bucket private.
- Do not write screenshots, session cookies, or live-view links into this public repository.
- A live screencast URL is a credential for that run. Serve it only through the signed-in app.
