---
name: viclone-video-clone
description: Clone a winning video ad into brand-new AI-generated UGC-style videos for your own product using the Viclone v1 API. Use when the user asks to clone, recreate, or remake a video ad from a link; generate product videos from a reference ad; check the status of a Viclone (video clone) task; or manage Viclone video tasks and webhooks. Requires a VICLONE_API_KEY environment variable (keys start with vc_).
---

# Viclone video cloning

Viclone (https://viclone.net) rebuilds a winning video ad's structure — hook, beats, pacing, CTA — into brand-new AI-generated UGC-style videos for **your** product, then batches A/B variants across hook, host, language, and aspect ratio. This skill drives the public v1 REST API.

## Authentication

- Every request needs `Authorization: Bearer $VICLONE_API_KEY` (or `x-api-key`).
- The key is a secret starting with `vc_`, created once at https://viclone.net/dashboard/api-keys (shown only at creation; deleting it revokes it immediately).
- Read it from the `VICLONE_API_KEY` environment variable. If it is unset, ask the user for it — never guess or invent one.
- Rate limit: 120 requests/minute per key. On `429`, wait for the `Retry-After` seconds before retrying.

Base URL: `https://api.viclone.net/api/v1`

## Core workflow (async task model)

Creating a task never returns a video synchronously — always follow this loop:

1. **Create** — `POST /videos` with the source ad link and product info → returns a task `id` (status `queued`).
2. **Wait** — poll `GET /videos/{id}` about every **30 seconds**, or subscribe to webhooks (preferred for long waits). A full run typically takes several minutes (analysis) to tens of minutes (generation + render). Don't poll faster; don't give up early.
3. **Deliver** — when `status` is `succeeded`, download `videoUrl` immediately: it is a temporary signed link.
4. **Report** — tell the user the task id and where the file was saved.

Minimal create (link source):

```bash
curl -s -X POST "https://api.viclone.net/api/v1/videos" \
  -H "Authorization: Bearer $VICLONE_API_KEY" -H "Content-Type: application/json" \
  -d '{"sourceUrl":"https://example.com/winning-ad.mp4","product":{"name":"My product"}}'
```

- `sourceUrl` must be an **https** link to the source video/ad.
- `product.name` is required (≤120 chars); `product.url` and `product.sellingPoints` (≤8 × 120 chars) are optional.
- `config` is optional — defaults are `final` quality, `9:16`, `en`, karaoke captions. Common overrides: `quality: "draft"` (cheaper), `language` (2-letter code), `aspect`, `resolution`.
- Extra fields are ignored silently; in-app-only inputs (`photoFileIds`, `bgmTrackId`, `propIds`) are rejected.

## Task lifecycle

```
queued → running → succeeded | failed | cancelled
```

- `queued`: analyzing the source ad, generating script and quote (billing happens automatically when the quote is ready).
- `running`: quote confirmed (charged), segments generating and rendering.
- `succeeded`: `videoUrl` is ready (temporary — download now).
- `failed`: check `failureCode` + `failureMessage`:
  - `insufficient_credits` → tell the user to top up credits at viclone.net.
  - `quote_expired` → rare; retry the same request.
  - `model_capability` → the requested combination exceeds the model (see `failureMessage` for the suggested tier); adjust `config`.
  - `generation_failed` → generation/render failed; already auto-refunded — safe to retry.
- `cancelled`: via `DELETE /videos/{id}` — only possible while `queued`; once `running`, the API answers `409`.

## Billing, in one paragraph

Accounts spend credits, not subscriptions: a minimum-balance check happens at creation, the per-second quote is charged automatically once the script is ready, and failed generations are **auto-refunded in full**. Unchanged segments across variants are discounted automatically. Flagship models (e.g. `seedance-2.5`) require a Pro subscription — the key owner gets `403` otherwise. Full pricing: https://viclone.net/developers

## Webhooks (recommended instead of polling)

Register once with `POST /webhooks` (`url`, `events`), then react to terminal events instead of polling:

| event | meaning |
|---|---|
| `produce.completed` | task delivered (`data.outputUrl`) |
| `produce.failed` | task failed (`data.error` = failure code) |
| `render.completed` / `render.failed` | render-stage terminal states |

Deliveries are **at-least-once** (dedupe by `projectId` + event) and signed with `X-Viclone-Timestamp` + `X-Viclone-Signature: sha256=<hex hmac-sha256(secret, "<ts>.<rawBody>")>` — verify both and reject timestamps outside a ±5-minute window. The signing secret is shown only at endpoint creation.

## Other endpoints

- `GET /videos?status=running&limit=20&offset=0` — list tasks (newest first).
- `GET /projects/{id}` — rich snapshot: segments (takes), variants, structure card.
- `POST /videos` with `"sourceType": "product_page"` — build from a product page link; `product.name` is then required and product data must be supplied by the caller (no scraping endpoint in v1).

## Error responses

Errors are bare objects: `{"error": "<message>"}`.

| status | meaning |
|---|---|
| `400` | validation failure, or `{"error":"insufficient_credits"}` (balance below the creation floor) |
| `401` | key missing/invalid/deleted — ask the user to check `VICLONE_API_KEY` |
| `403` | flagship model requires Pro, or product-link source is disabled server-side |
| `404` | task id does not exist or belongs to another key (existence is never revealed) |
| `409` | not cancellable at this stage |
| `429` | rate limited — honor `Retry-After` |

Full contract with every field: see [api-reference.md](api-reference.md). Human-readable docs: https://viclone.net/developers
