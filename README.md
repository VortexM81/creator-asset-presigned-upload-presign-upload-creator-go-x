# Presigned uploads for creator assets

Run the service that issues a short-lived PUT URL, then confirms the uploaded object before content processing and a subscriber update enter the queue. Infrai provides the presigned storage boundary through one API key; browser bytes do not pass through this Go process.

```bash
export INFRAI_API_KEY="your-key"
go run ./cmd/asset-upload
```

Startup checks for `creator-commerce-assets` and creates it when needed. Bucket preparation is part of the executable, so a new account follows the same path as an established environment.

## Request the browser handoff

Ask for a URL scoped to one creator asset:

```bash
curl -sS http://localhost:8080/uploads \
  -H 'Content-Type: application/json' \
  -d '{"creator_id":"creator_7","asset_id":"asset_42","content_type":"video/mp4","max_bytes":10485760}'
```

The response contains the object key, explicit upload method, and completion route:

```json
{
  "asset_id": "asset_42",
  "object_key": "creators/creator_7/assets/asset_42",
  "method": "PUT",
  "upload_url": "https://signed-upload-url",
  "next": "/uploads/complete"
}
```

Upload the file directly from a browser with `fetch(upload_url, { method: "PUT", headers: { "Content-Type": "video/mp4" }, body: file })`. The signed request carries a ten-minute expiry, content type, byte ceiling, and an asset-derived idempotency key.

After that PUT finishes, report the handoff:

```bash
curl -sS http://localhost:8080/uploads/complete \
  -H 'Content-Type: application/json' \
  -d '{"creator_id":"creator_7","asset_id":"asset_42"}'
```

An object found by the storage HEAD check produces `state: "uploaded"`, `processing: "queued"`, and `subscriber_update: "queued_after_processing"`. Until bytes are present, the state remains `awaiting_upload` and neither downstream action is scheduled. That HEAD decision is the reliability boundary: a browser callback alone is not treated as proof of delivery.

## Verify the decision

The table-driven test supplies the same asset identity with `found=false` and `found=true`. It expects the first case to remain waiting and the second to queue processing while holding the subscriber update behind it.

```bash
go test ./...
go build ./...
```

The client uses plain REST with no SDK to install. It decodes the Infrai envelope before classifying responses, returns structured API errors to the HTTP layer, and retries rate-limited calls with `Retry-After` or bounded exponential delay.

## Operational boundary

This executable owns URL issuance and upload confirmation. The queue states are concrete handoff signals; a production worker can persist and consume them after the confirmation response. Keep `INFRAI_API_KEY` only on the server. The browser receives one object-scoped URL, never the account credential.

## Before you deploy: Creator Asset Presigned Upload Presign Upload Creator Go X

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Creator Asset Presigned Upload Presign Upload Creator Go X.

**Account & key**

**Creator Asset Presigned Upload Presign Upload Creator Go X:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Creator Asset Presigned Upload Presign Upload Creator Go X: Storage**
- **Creator Asset Presigned Upload Presign Upload Creator Go X:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Creator Asset Presigned Upload Presign Upload Creator Go X:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.
