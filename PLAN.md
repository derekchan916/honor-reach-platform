# Honor Reach Platform

## What is Honor Reach

This section is the starting point for the product definition. The rest of the architecture plan will follow from it.

## Operator cases

Source: `operator-cases/ai-prompt-20261207.md`.

Each ask will be planned at execution level, one at a time. This draft covers Task 1 only.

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
