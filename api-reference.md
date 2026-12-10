# Viclone API v1 — reference

Machine-facing video generation API. API-key auth (`vc_` prefix), async task model: creation returns only a task id; results arrive via polling or webhooks.

Base URL: `https://api.viclone.net/api/v1`
Docs page: https://viclone.net/developers · OpenAPI mirror: https://viclone.net/docs/api-v1.md

## Authentication

Both headers are equivalent (`Authorization` preferred):

```
Authorization: Bearer vc_xxxxxxxxxxxx...
x-api-key: vc_xxxxxxxxxxxx...
```

- Keys are created in **Dashboard → API keys** (https://viclone.net/dashboard/api-keys); the plaintext is shown once at creation. Store it in `VICLONE_API_KEY`.
- Deletion is immediate and irreversible (no soft revocation) — integrations get `401` right away.
- Sliding-window rate limit: **120 requests/minute/key**; exceeding returns `429` with `Retry-After` (seconds).

```bash
curl "https://api.viclone.net/api/v1/videos/<id>" \
  -H "Authorization: Bearer $VICLONE_API_KEY"
```

## Create a video task

```
POST /api/v1/videos
Content-Type: application/json

{
  "sourceUrl": "https://example.com/source-ad.mp4",
  "product": {
    "name": "My product",
    "url": "https://example.com",
    "sellingPoints": ["fast", "cheap"]
  },
  "config": {
    "videoModel": "seedance-2.0-mini",
    "quality": "final",
    "resolution": "1080p",
    "aspect": "9:16",
    "language": "en",
    "captions": "karaoke"
  }
}
```

Rules:

- `sourceUrl` — required, **https** link to the source video/ad (the analyzer extracts structure, script, and material references from it).
- `sourceType` — optional, default `"link"`; `"product_page"` switches to product-page mode (below).
- `product.name` — required, ≤120 chars. `product.url`, `product.sellingPoints` (≤8 items × 120 chars) optional.
- `config` — entirely optional (defaults: `final` / `9:16` / `en` / `karaoke`). `quality: "draft"` costs fewer credits (low-res draft).
- `resolution` — optional (`480p` / `720p` / `768p` / `1080p`); must be a resolution tier the resolved model declares (`creditsPerSec.byResolution`). Unsupported combos are rejected during quote negotiation → task ends `failed` with `failureCode: "model_capability"`.
- Flagship models (e.g. `seedance-2.5`, retail multiplier ≥10×) require a **Pro** subscription — non-Pro key owners get `403`.
- Unknown fields are silently ignored; in-app-only inputs (`photoFileIds`, `bgmTrackId`, `propIds`) are not accepted.

**Response `201`** (task queued — a video is never returned synchronously):

```json
{ "id": "7c9e…", "status": "queued", "stage": "ingest", "title": "My product", "createdAt": "2026-09-24T00:00:00.000Z" }
```

**Errors**: `400 {"error":"insufficient_credits"}` (balance below the creation floor), `400` (validation), `403` (flagship needs Pro; product-page source additionally gated by `PRODUCT_PAGE_ENABLED`), `401` (bad key).

### Billing semantics

- Creation only checks a **minimum balance** floor (default 30 credits, configurable).
- After analysis, once script and quote are ready, the per-second quote is **charged automatically**, then production starts.
- Production failures are **auto-refunded in full**; `insufficient_credits` / `quote_expired` failures are never charged.

## Product-page source (`sourceType: "product_page"`)

Product data is **caller-supplied** — v1 exposes no scraping endpoint. `sourceUrl` is the product page link; `product.name` is required (also the task title):

```bash
curl -X POST "https://api.viclone.net/api/v1/videos" \
  -H "Authorization: Bearer $VICLONE_API_KEY" -H "Content-Type: application/json" \
  -d '{
    "sourceType": "product_page",
    "sourceUrl": "https://shop.example.com/products/hydra-bottle",
    "product": {
      "name": "HydraBottle Pro",
      "url": "https://shop.example.com/products/hydra-bottle",
      "sellingPoints": ["keeps drinks cold", "1L wide mouth"]
    },
    "config": { "language": "en", "aspect": "9:16", "quality": "final" }
  }'
```

Differences from `"link"`:

- `product.name` required, non-blank (`400`); blank-name requests are rejected.
- `product.photoFileIds` not accepted for this source.
- Analysis performs **zero web scraping** for this mode; everything else (pipeline, quote, billing) is identical.
- `403 {"error":"Product link import is not enabled"}` when the server-side product-page gate is off.
- Creation-phase errors are limited to `400`/`401`/`403`/`429` — no `402`/`503` (those belong to the in-app scrape endpoint); later failures surface as task `failureCode`.

## Query tasks

```
GET /api/v1/videos/<id>                               # single task
GET /api/v1/videos?status=running&limit=20&offset=0   # list (newest first)
```

```json
{
  "id": "7c9e…",
  "status": "running",
  "stage": "takes",
  "title": "My product",
  "createdAt": "2026-09-24T00:00:00.000Z",
  "updatedAt": "2026-09-24T00:02:11.000Z",
  "failureCode": null,
  "failureMessage": null,
  "videoUrl": null
}
```

### Status machine

| status | meaning |
|---|---|
| `queued` | queued / analyzing + scripting |
| `running` | quote confirmed (charged), segments generating + rendering |
| `succeeded` | done, `videoUrl` available |
| `failed` | see `failureCode` + `failureMessage` |
| `cancelled` | cancelled by the owner |

**Failure codes**: `insufficient_credits` (auto-charge found an empty balance), `quote_expired` (rare — retry the same request), `model_capability` (requested combo exceeds the model; message names the unsupported capability + suggested tier), `generation_failed` (generation/render failed — already auto-refunded).

`videoUrl` is a (possibly signed) object-storage direct link with **limited validity — download and re-host promptly**.

## Cancel a task

```
DELETE /api/v1/videos/<id>   → 204
```

Only while `queued` (before the quote is confirmed — nothing charged yet). A `running` task answers `409 {"error":"Not cancellable at this stage"}`.

## Webhook notifications

Register once with `POST /api/v1/webhooks` (`url`, `events`); terminal states are pushed (at-least-once — dedupe by `projectId` + event):

| event | fired when |
|---|---|
| `produce.completed` | task delivered (`data.outputUrl`) |
| `produce.failed` | task failed (`data.error` = failure code) |
| `render.completed` / `render.failed` | render-stage terminal states |

Every delivery carries `X-Viclone-Timestamp` and `X-Viclone-Signature: sha256=<hex hmac-sha256(secret, "<ts>.<rawBody>")>` with a ±5-minute replay window. The secret is returned only once at endpoint creation.

## REST conventions

- Errors are bare objects `{"error": "<message>"}` (the in-app API uses `{success, data}` envelopes — v1 does not).
- `401` never distinguishes invalid/disabled/expired (no probing); `429` includes `Retry-After`.
- Rich snapshot endpoint: `GET /api/v1/projects/<id>` (segment takes, variants, structure card).
- OpenAPI doc: `GET /api/doc` in non-production environments (Scalar UI at `/api/docs`).

## End-to-end quickstart

```bash
export VICLONE_API_KEY="vc_..."   # Dashboard → API keys

# 1. create
ID=$(curl -s -X POST "https://api.viclone.net/api/v1/videos" \
  -H "Authorization: Bearer $VICLONE_API_KEY" -H "Content-Type: application/json" \
  -d '{"sourceUrl":"https://example.com/ad.mp4","product":{"name":"My product"}}' \
  | jq -r .id)

# 2. poll until terminal (or wait for the webhook)
curl -s "https://api.viclone.net/api/v1/videos/$ID" -H "Authorization: Bearer $VICLONE_API_KEY"

# 3. download the result (videoUrl is temporary)
curl -L -o out.mp4 "$(curl -s "https://api.viclone.net/api/v1/videos/$ID" \
  -H "Authorization: Bearer $VICLONE_API_KEY" | jq -r .videoUrl)"
```
