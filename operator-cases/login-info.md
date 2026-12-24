# Login information

Extracted from `operator-cases/ai-prompt-20261207.md`, plus public API and MCP access notes for 蓝鲸BI and 蓝鲸选品.

This repository is public. Do not commit passwords, API keys, MCP keys, or `secret-key` values. Web login and API/MCP access are separate. A website login does not by itself provide an API key.

A new agent should start here, then open the official pages listed below. Keys and account-specific URLs come from the product UI or from the operator. Whether this account already has a paid API or MCP package has not been verified.

## OMS

- Login is described as already available.
- No URL, username, or password is listed in the source file.

## 领星

- Login is described as already available.
- No URL, username, or password is listed in the source file.

## Mercado Livre shops

- Login information is referenced as being in `Task 4 - 店铺账号密码&2FA认证(1)`.
- That attachment is not in the source file, so no shop usernames, passwords, or 2FA details were available to extract.

## 蓝鲸BI

蓝鲸BI (`lán jīng` BI) holds this team's own Mercado Livre shop data: sales, refunds, orders, ads, costs, and profit. Use it for Task 2 Mercado Livre revenue and profit, and for Task 5 sales data.

### Web login

- URL: https://dayu.lingdongsz.com/uranus/#/login?redirect=%2Findex
- Username: dayu1
- Password: not present in the source markdown

### MCP access

The public 蓝鲸BI integration is an MCP server. The official page lists 12 MCP tools. A public 蓝鲸BI REST OpenAPI page was not found.

- Official page: https://www.lingdongsz.com/h-col-165.html
- Buy the package: log in to 蓝鲸BI, open the left menu **MCP 套餐**, choose a monthly, quarterly, or yearly package, and pay.
- Get the URL and key: left menu **系统管理 → 用户管理**, then click **使用MCP** on the account row.
- MCP URL shape: `https://XXX.lingdongsz.com/bimcp`. Copy the account-specific URL from **使用MCP**. Do not guess the host.
- Auth: request header `X-API-Key`.
- Sites named on the public page: `MLM` Mexico, `MLB` Brazil, `MLA` Argentina, `MLC` Chile, `MCO` Colombia, `MLU` Uruguay.

MCP tools listed on the official page:

| Tool | What it returns |
| --- | --- |
| `/getSiteList` | Site list and exchange rates |
| `/getShopPermissionList` | Authorized shops, site, and warehouse type |
| `/getUserPackageUsage` | Package quota, used, and remaining calls |
| `/getSalesForm` | SKU sales and profit: sales, refunds, actual sales, net profit, commission, logistics fees |
| `/getGoodsOverview` | SKU stock and same-day sales |
| `/getOrderList` | Order-level detail, logistics, settlement, cancel reason |
| `/getPadsList` | Product ad spend and return |
| `/getTrendTable` | One product's daily sales, visits, conversion, stock, and ads |
| `/getGoodsCostList` | Purchase cost, first-leg freight, and custom cost, in CNY |
| `/getGoodsSpecCostList` | Variant cost entry status |
| `/updateCost` | Writes purchase cost, first-leg freight, and custom cost. This write takes effect immediately, recalculates profit, and cannot be undone. |
| `/getStorageList` | FULL warehouse storage fees |

The public page says net profit uses the costs entered in 蓝鲸BI. Missing costs are returned as 0, which makes net profit look higher. The Task 2 fields **额外费用** (overseas warehouse fee) and **其他费用** (sales tax) are not named on that public MCP page. Check the live tool response before mapping those two fields.

## 蓝鲸选品

蓝鲸选品 (`lán jīng xuǎn pǐn`) holds Mercado Livre market data: products, shops, keywords, category trends, and a profit calculator. Use it for Task 5 macro market data. It does not return this team's shop orders, refunds, or recorded costs.

### Web login

- URL: https://xp.lingdongsz.com/#/home
- Login method: manually scan a QR code
- No username or password is listed in the source file.

### OpenAPI access

蓝鲸选品 has a public REST OpenAPI.

- Overview: https://www.lingdongsz.com/h-nd-380.html
- Interactive docs: https://xpopen.lingdongsz.com/doc/
- Protocol: REST + JSON
- Auth: request header `secret-key`
- Sites: `MLM` Mexico, `MLB` Brazil, `MLA` Argentina, `MLC` Chile, `MCO` Colombia
- Key and package: the overview page says to contact the vendor for the key and package. Public contact on that page: 郑女士, 15302673205, zhengzhenzhu@lingdongsz.com
- Open the interactive docs for the live path list and request details. The overview page lists 25 endpoints. The interactive docs also list catalog search, catalog detail, and catalog daily data.

Overview endpoints:

| Method | Path | What it returns |
| --- | --- | --- |
| POST | `/items/search` | Product search |
| POST | `/seller/search` | Shop search |
| GET | `/rate/{siteId}` | Site exchange rate |
| GET | `/item/info` | Product summary |
| GET | `/item/daily` | Product daily history |
| GET | `/item/monthly` | Product monthly history |
| GET | `/item/review` | Product reviews |
| GET | `/item/keyword/reverse` | Keywords that send traffic to a product |
| POST | `/keywords/search` | Hot keywords |
| POST | `/calculator/calc/full` | FULL warehouse profit |
| POST | `/calculator/calc/cbt` | CBT self-ship profit |
| POST | `/calculator/sale/fee` | Category commission |
| GET | `/calculator/weight/info` | FULL last-mile freight table |
| GET | `/calculator/cbt/weight/info` | CBT freight table |
| GET | `/user/cost/info` | Package usage |
| GET | `/user/visit/log` | Call log |
| GET | `/trends/statistical` | Category totals |
| GET | `/trends/sold/his` | Category sales history |
| GET | `/trends/sale/list` | Category sales distribution |
| GET | `/trends/price/list` | Category price distribution |
| GET | `/trends/new/items` | New-product opportunity |
| GET | `/trends/brand/top/brands` | Top brands |
| GET | `/trends/brand/top/items` | Top products |
| GET | `/trends/brand/top/sellers` | Top shops |
| GET | `/trends/store/inventoryType` | FULL / CBT / LOCAL warehouse mix |

### MCP access

蓝鲸选品 also has an MCP server for the same market-research area.

- Config page: https://www.lingdongsz.com/h-nd-354.html
- Tool docs: https://www.lingdongsz.com/h-nd-381.html
- Key page: https://xp.lingdongsz.com/#/mcpServer
- Key source: the 蓝鲸选品 purchase page, or the MCP server page above
- MCP URL: `https://xpmcp.lingdongsz.com/mcp`
- Auth: request header `X-API-Key`, or query parameter `secret-key`. Prefer the header so the key stays out of URL logs.

## Which API to use

| Need | Where to look |
| --- | --- |
| This team's Mercado Livre sales, refunds, orders, ads, costs, and profit | 蓝鲸BI MCP |
| Mercado Livre market size, growth, keywords, competing products, and category trends | 蓝鲸选品 OpenAPI or 蓝鲸选品 MCP |
| Task 2 Mercado Livre dashboard | 蓝鲸BI |
| Task 5 product stars | 蓝鲸BI for own sales and margin, plus 蓝鲸选品 for the wider market |

蓝鲸BI and 蓝鲸选品 use separate packages, keys, and URLs. Copy each key from its own product page.
