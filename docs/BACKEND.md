# Backend

The backend serves the aquarium. It runs in containers on AWS and is designed separately; this doc holds the API contract the frontend depends on. The frontend side is in [FRONTEND.md](FRONTEND.md#data-and-api).

## Aquarium API

Each fish is a photo cutout swimming around a tank, and there is one tank per month. CloudFront routes `/api/*` on k41studio.com to the backend, so all paths below are under `/api`.

| Endpoint | Returns |
| --- | --- |
| `GET /tanks` | Every month that has a tank, oldest first, with its fish count: `[{ "month": "2026-11", "count": 7 }]`. The newest is this month's tank, the only one open for new fish. |
| `GET /tanks/{month}/fish` | All fish in that month's tank: `[{ "id", "name", "addedBy", "imageUrl", "createdAt" }]`. `addedBy` is optional. `imageUrl` is a path on k41studio.com, served through CloudFront. |
| `POST /fish` | The created fish. A `multipart/form-data` body with the image, `name` (required, at most 20 characters) and `addedBy` (optional). |

- **The server decides the month.** Each new fish goes into the current month's tank by the server's clock, so a visitor can't add a fish to a closed tank. The client never sends a month. Which time zone defines the month (UTC or Toronto) is still open.
- **Uploads:** the browser compresses the photo to a target size before uploading. The backend enforces its own maximum size and validation, since the browser can be bypassed.
- **Caching:** fish images can't be modified and closed tanks can't change, so both are cached indefinitely. `GET /tanks` and this month's fish list are refreshed whenever a new fish is added.

## Future work

- **Fish modification and deletion:** needs an auth model (admin, uploader) and cache invalidation.
- **Pagination:** newest-first, cursor-based pages within a month's tank (`GET /tanks/{month}/fish?before=<createdAt>&limit=N`). Pages with a cursor are cached forever, and only page 1 is refreshed. The frontend renders fixed-height blocks of fish, unrenders blocks out of view, and fetches the next block lazily.
- **Moderation:** AWS Rekognition to screen uploaded images.
- **AWS WAF:** body-size and per-IP rate-limit rules at the edge, to stop oversized or spam uploads before they reach the backend.
