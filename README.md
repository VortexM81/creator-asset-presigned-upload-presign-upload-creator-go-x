# Presigned uploads for creator assets

Run the service that mints a short-lived PUT URL, then verifies the uploaded object before content processing and the subscriber update get queued. Infrai handles the presigned storage boundary behind one API key. Browser bytes go straight to storage, not through this Go service.

```bash
export INFRAI_API_KEY="your-key"
go run ./cmd/asset-upload
```

On startup it checks for `creator-commerce-assets` and creates it if missing. Bucket setup lives in the binary, so a fresh account and an existing environment go through the same flow.

## Request the browser handoff

Request a URL scoped to a single creator asset:

```bash
curl -sS http://localhost:8080/uploads \
  -H 'Content-Type: application/json' \
  -d '{"creator_id":"creator_7","asset_id":"asset_42","content_type":"video/mp4","max_bytes":10485760}'
```

The response gives you the object key, the exact upload method, and the completion route:

```json
{
  "asset_id": "asset_42",
  "object_key": "creators/creator_7/assets/asset_42",
  "method": "PUT",
  "upload_url": "https://signed-upload-url",
  "next": "/uploads/complete"
}
```

Upload the file directly from the browser with `fetch(upload_url, { method: "PUT", headers: { "Content-Type": "video/mp4" }, body: file })`. The signed request includes a ten-minute expiry, content type, byte limit, and an asset-derived idempotency key.

Once that PUT completes, report the handoff:

```bash
curl -sS http://localhost:8080/uploads/complete \
  -H 'Content-Type: application/json' \
  -d '{"creator_id":"creator_7","asset_id":"asset_42"}'
```

If the storage HEAD check finds the object, you get `state: "uploaded"`, `processing: "queued"`, and `subscriber_update: "queued_after_processing"`. If the bytes are not there yet, the state stays `awaiting_upload` and nothing downstream is scheduled. That HEAD check is the actual reliability boundary. A browser callback by itself does not count as delivery.

## Verify the decision

The table-driven test uses the same asset identity with `found=false` and `found=true`. It expects the first case to stay waiting, and the second to enqueue processing while keeping the subscriber update behind it.

```bash
go test ./...
go build ./...
```

The client is plain REST. No SDK install step. It unwraps the Infrai envelope before classifying responses, returns structured API errors to the HTTP layer, and retries rate-limited calls with `Retry-After` or bounded exponential backoff.

## Operational boundary

This binary is responsible for URL issuance and upload confirmation. The queue states are explicit handoff signals. A production worker can persist and consume them after the confirmation response returns. Keep `INFRAI_API_KEY` on the server only. The browser gets one object-scoped URL, never the account credential.

## Before you deploy: Creator Asset Presigned Upload Presign Upload Creator Go X

The example above stays intentionally small. A few pieces still need to be wired for production use. The notes below apply to Creator Asset Presigned Upload Presign Upload Creator Go X.

**Account & key**

**Creator Asset Presigned Upload Presign Upload Creator Go X:** Sign in once at the [Infrai console](https://infrai.cc) to get a key; it is one key and one bill across every capability, from any language over plain HTTP. Top-ups, autorecharge, and usage docs are here: https://docs.infrai.cc.

**Creator Asset Presigned Upload Presign Upload Creator Go X: Storage**
- **Creator Asset Presigned Upload Presign Upload Creator Go X:** Create the bucket with the correct ACL/region first (`POST /v1/storage/bucket/create`); configure CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Creator Asset Presigned Upload Presign Upload Creator Go X:** Presigned URLs expire, so keep the lifetime as short as your flow allows. Stored objects bill by GB·month; add a TTL/lifecycle rule so unused blobs get cleaned up.