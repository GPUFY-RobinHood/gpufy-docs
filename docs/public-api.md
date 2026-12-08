# Public API reference

Base URL: `https://gpufy.xyz/api/v1`. Read-only routes below do not require a wallet session. An optional `x-api-key` can be obtained through the developer portal; keys must be kept private.

| Method | Path | Purpose |
|---|---|---|
| GET | `/public/stats` | Protocol counts and chain configuration |
| GET | `/public/gpus` | Currently verified nodes; GPU filters and pagination |
| GET | `/gpus/{id}` | GPU by database id or nodeId |
| GET | `/gpus/{id}/reputation` | Current score, explanation and history |
| GET | `/gpus/{id}/attestations` | Paginated attestation history |
| GET | `/public/providers` | Provider list |
| GET | `/public/providers/{address}` | Provider GPU/reputation aggregate |
| GET | `/public/leaderboard` | Reputation ranking |
| GET | `/public/verifiers` | Verifier records |
| GET | `/public/verify/{gpuId}` | API-assembled GPU trust view |
| GET | `/public/passport/{tokenId}` | Passport metadata and current status |
| GET | `/public/assurance` | Assurance descriptions |
| GET | `/public/compatibility` | Supported backends and calibrated profiles |
| GET | `/attestations` | Attestation list |
| GET | `/attestations/{id}` | Attestation report and canonical bytes when available |
| GET | `/attestations/{id}/verify` | Attestation validity and report checks |
| GET | `/verification/{id}` | Challenge/attempt status |

GPU filters: `q`, `vendor`, `provider`, `online`, `sort`, `page`, `limit`. Supported SDK sort values are `reputation`, `tflops`, `recent`, `lastVerified`. Paginated responses use `items`, `page`, `limit`, `total`, `pages`. Empty results are valid. Reputation and passport status can change; do not cache validity indefinitely.

Errors use `{ "error": { "code": "…", "message": "…", "details": {} } }`, with optional details. Check HTTP status before reading success fields. Rate limits apply; respect HTTP 429 and server retry instructions. The published OpenAPI endpoint includes additional routes outside this core documentation; this repository intentionally omits admin and inactive financial endpoints.

Worker flow uses a one-time code for `POST /worker/enroll`; subsequent heartbeat/challenge/result/stage/opening requests use a revocable bearer credential. These are implemented by the public worker; never paste credentials into public examples. Provider draft creation, registration confirmation and verification requests use the authenticated dashboard/SIWE flow. No admin procedure is documented here.

The local [public-read OpenAPI subset](../api/public-read.openapi.json) enumerates only the documented GET surface. It is a curated endpoint index, not a complete response schema or the production OpenAPI document.

[Documentation index](../README.md)
