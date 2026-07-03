---
name: admapix
description: "AdMapix raw data layer for ad creatives, apps, rankings, downloads/revenue, and market metadata. Returns structured JSON from the AdMapix API; the calling agent composes and analyzes. Use for æå¹¿å, æ¾ç´ æ, å¹¿åç´ æ, ç«ååæ, æè¡æ¦, ä¸è½½é, æ¶å¥, å¸åºåæ, Appæ°æ®, ad creative, search ads, app intelligence, rankings, downloads, revenue, market data."
metadata: {"openclaw":{"primaryEnv":"ADMAPIX_API_KEY"}}
---

# AdMapix Data Layer

A thin client over the AdMapix read API. It fetches **raw structured data** and returns it as JSON. It does **not** analyze, summarize, rank, generate pages, or run autonomous research â the calling agent (e.g. Claude Code, Codex) decides which endpoints to call, composes multi-call workflows from the metadata, and does any analysis itself.

**Out of scope** (never done inside this skill): HTML/H5 page generation, hosted "deep research", autonomous multi-step research, summaries, insights, recommendations, dashboards, message-send.

## Auth

Use `ADMAPIX_API_KEY` as the `X-API-Key` header. Never print or expose the key.

```bash
admapix_auth_header="X-API-Key: ${ADMAPIX_API_KEY}"
# GET
curl -s "https://api.admapix.com/api/data/{endpoint}?{params}" -H "$admapix_auth_header"
# POST
curl -s -X POST "https://api.admapix.com/api/data/{endpoint}" \
  -H "$admapix_auth_header" -H "Content-Type: application/json" -d '{...}'
```

For creative search, prefer the `admapix.search_creatives` MCP tool when available; otherwise call `POST /api/data/search` directly.

### Step 1 â Check the key

Before any API call, verify the key is configured (without printing its value):

```bash
[ -n "${ADMAPIX_API_KEY:-}" ] && echo ok || echo missing
```

### Step 2 â If missing, show the setup guide

If the key is missing (and no MCP tool is available), do **not** call the API. Show the user how to get and configure a key â in their language â then ask them to retry. Detect language from the user's message.

**ä¸­æç¨æ·ï¼**

> ð éè¦åéç½® AdMapix API Key æè½ä½¿ç¨ï¼
> 1. æå¼ https://www.admapix.com æ³¨åè´¦å·
> 2. ç»å½åå¨æ§å¶å°æ¾å° **API Keys**ï¼åå»ºä¸ä¸ª Key
> 3. éæ©ä¸ç§æ¹å¼éç½®ï¼
>    - **OpenClaw / ClawHub**ï¼å¨ç»ç«¯è¿è¡ `openclaw config set skills.entries.admapix.apiKey "ä½ ç_API_KEY"`
>    - **éç¨ç¯å¢åé**ï¼å¨ç»ç«¯è¿è¡ `export ADMAPIX_API_KEY="ä½ ç_API_KEY"`
> 4. éç½®å®æåéæ°åèµ·æ¥è¯¢ â

**English users:**

> ð You need an AdMapix API Key to get started:
> 1. Sign up at https://www.admapix.com
> 2. After signing in, open **API Keys** in your dashboard and create one
> 3. Configure it one of these ways:
>    - **OpenClaw / ClawHub**: run `openclaw config set skills.entries.admapix.apiKey "YOUR_API_KEY"` in your terminal
>    - **Generic env var**: run `export ADMAPIX_API_KEY="YOUR_API_KEY"` in your terminal
> 4. Re-run your query after setup â

If the host provides a secure secret/config command, point the user to that instead. Never accept, echo, or store the key from chat â keep it out of responses, logs, and links. For programmatic callers, also return the `missing_api_key` error (see Error Handling).

## Endpoint Catalog

Each endpoint is a raw data source. **Read the listed reference file before using an endpoint you have not called yet** â it carries the exact params and response fields. Compose multiple calls as needed; the skill itself stays single-call-per-request and returns raw JSON.

### Creatives / ads â `references/api-creative.md`

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/data/search` | POST | Search ad creatives |
| `/api/data/count` | POST | Count creatives for a query |
| `/api/data/count-all` | POST | Counts broken down by dimension |
| `/api/data/distribute` | POST | Creative distribution breakdown |
| `/api/data/distribute-dims` | GET | Available distribute dimensions |
| `/api/data/content-detail` | GET | Single creative detail (`related=imagevideo|trend`) |
| `/api/data/item-apps` | POST | Apps associated with a creative |
| `/api/data/screen-types` | GET | Screen / element type codes |
| `/api/data/page-config` | GET | Search page config |

### Metadata / filters â `references/api-creative.md` + `references/param-mappings.md`

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/data/filter-options` | GET | **All filter metadata**: `countries`, `mediaChannels`, `adTypes`, `device`, `tradeLevel(Tree)`, `productModel`, etc. Pull this to discover valid codes for any filter. |

### Apps / products / companies â `references/api-product.md`

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/data/unified-product-search` | POST | Unified app/product search |
| `/api/data/product-search` | POST | Product search |
| `/api/data/company-search` | POST | Developer / company search |
| `/api/data/app-detail` | GET | App detail by `unifiedProductId` |
| `/api/data/developer-detail` | GET | Developer detail |
| `/api/data/app-profile` | GET | App profile |
| `/api/data/similar-apps` | POST | Similar apps |
| `/api/data/sdk-detail` | GET | SDKs used by a package |
| `/api/data/product-content-search` | POST | Creatives for a product |
| `/api/data/product-content-counts` | POST | Creative counts for a product |
| `/api/data/product-list`, `/for-product-list`, `/product-agg-list` | POST | Product lists / aggregations |

### Rankings â `references/api-ranking.md`

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/data/store-rank` | POST | App-store rankings (free / paid / grossing) |
| `/api/data/generic-rank` | POST | Generic ranking lists |
| `/api/data/store-categories` | GET | Store category codes |
| `/api/data/store-countries` | GET | Store country codes |

### Downloads & revenue (third-party estimates) â `references/api-download-revenue.md`

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/data/download-date`, `download-detail`, `download-country` | GET/POST | Download estimates by date / detail / country |
| `/api/data/revenue-date`, `revenue-detail`, `revenue-country` | GET/POST | Revenue estimates by date / detail / country |

> â ï¸ Download/revenue figures are third-party **estimates**, not official data. Return the raw numbers as-is; the calling agent must note they are estimates when presenting.

### Distribution â `references/api-distribution.md`

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/data/app-distribution` | POST | App-level distribution |
| `/api/data/global-promote` | POST | Global promotion data |

### Market â `references/api-market.md`

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/data/market-search` | POST | Market-level search / aggregation |

## Parameter Mapping

Read `references/param-mappings.md` to translate natural language into codes:

- creative type (`010`=video, etc.), industry (`trade_level1`: `602`=Game, `607`=Financeâ¦), country / region groups, relative date ranges, sorting, page size.
- For codes not in param-mappings (sub-industries, media channels, devices, store categoriesâ¦), pull `GET /api/data/filter-options` or the endpoint-specific dimension call (e.g. `store-categories`).

For the creative `search` endpoint, `page_size` is capped at **10** (clamp any larger request down to 10; use `page` for more). Other list endpoints use their own documented ranges.

## Output Rules

Return the API response as **raw structured JSON** â keep the API field names; do not rename, drop, summarize, rank, or editorialize. The calling agent composes and analyzes.

- Response shapes vary by endpoint. Creative search via direct API returns `pageIndex` / `pageSize` / `totalSize` / `list`; the MCP tool additionally wraps it with `request` / `page` / `page_size`. `totalSize` may be `null` on filtered queries â use the length of `list`.
- An empty `list` is a valid result (no matches), not an error.
- Pass through extra fields (e.g. `gptCorrect` spelling suggestions) unchanged; do not silently swap a keyword.

Do not: generate H5 / landing / card / dashboard pages, hide records behind links, run hosted "deep research" or autonomous multi-step research, or produce analysis / recommendations unless the user explicitly asks after receiving the data.

## Error Handling

**Agent-level** (no request was made â no MCP tool and `ADMAPIX_API_KEY` is missing):

```json
{ "error": { "code": "missing_api_key", "message": "Missing ADMAPIX_API_KEY environment variable", "retry": false } }
```

**API-level** (the call returned a non-2xx status). The API responds with `{ "detail": "...", "code": "..." }`; surface it plus the HTTP status, and never print the key. HTTP 401 with `INVALID_API_KEY` / `NOT_AUTHENTICATED` means the key is missing, malformed, or disabled â do not retry:

```json
{ "error": { "code": "invalid_api_key", "http_status": 401, "message": "Invalid API key format", "retry": false } }
```
