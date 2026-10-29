# Rate limiting (v2 API only)

All read endpoints of the WDSF API are rate limited. Limits are applied **per API token**, so your
budget is yours alone — traffic from other integrations does not affect it. Requests without a token
share a budget per client IP (they are rejected by authentication anyway).

## Limits at a glance

| Category | Limit | Endpoints |
|---|---|---|
| **Exports** | 1 request per minute, per export endpoint | `GET /api/2/couple/export`, `GET /api/2/person/export` |
| **Lists (filtered)** | 3 requests per second | Any list endpoint called with at least one filter parameter |
| **Lists (unfiltered)** | 1 request per second | Any list endpoint called without filters (`page`/`pageSize` alone do **not** count as filters) |
| **Detail reads** | 20 requests per second | All `GET .../{id}` endpoints, `GET /api/2/age/CheckForCompetition/...` and `GET /api/2/participant/{participantId}/music` |
| **Writes** | not rate limited | All `POST`/`PUT`/`DELETE` endpoints |

The list endpoints are: `competition`, `participant`, `official`, `couple`, `person`,
`person/export`\*, `team`, `group`, `country`, `age`, `ranking` and `schedule`.
(\* `person/export` and `couple/export` are governed by the stricter export limit above.)

The Swagger UI, the OpenAPI documents, the landing page and the health endpoint are not rate limited.

## How the buckets work

- Windows are **fixed**: an export budget resets at the start of the next minute, list/detail budgets
  at the start of the next second.
- Each export endpoint has its **own** budget — downloading the couple export does not lock you out
  of the person export.
- Filtered and unfiltered list requests draw from **separate** budgets, so mixing them does not
  starve either.
- **Short list bursts are queued, not rejected.** Up to 2 list requests over the limit wait for the
  next window (adding roughly a second each) instead of failing. Anything beyond that queue is
  rejected. Export and detail requests are never queued.

## When you exceed a limit

The API responds with **HTTP 429 Too Many Requests**:

- A `Retry-After` header tells you how many seconds to wait before retrying.
- The body is the standard status message (always JSON):

```json
{
  "code": 429,
  "messageId": 10100,
  "message": "Too many requests. Reduce the request rate and retry."
}
```

A 429 response is cheap for the server and is not billed against any budget — but a client that
ignores `Retry-After` and hammers the API only keeps resetting its own waiting time.

## Recommendations for clients

- **Honor `Retry-After`.** Back off for the indicated number of seconds; do not retry in a tight loop.
- **Use filters.** A filtered list is both faster for you and three times cheaper against your budget
  than an unfiltered scan.
- **Cache the stable lists.** `country` and `age` responses carry
  `Cache-Control: private, max-age=3600` — cache them for an hour instead of re-fetching. Rankings
  requested with a **past** `date` filter are historical snapshots and may be cached for a day.
- **Schedule exports.** The export endpoints return the full dataset; fetch them at most once per
  run (or per day) and work from your copy.
- **Spread out startup.** If your application loads several lists when it starts, request them
  sequentially rather than firing them all at once — the queue absorbs a small burst, but a large
  parallel burst will see 429s.
