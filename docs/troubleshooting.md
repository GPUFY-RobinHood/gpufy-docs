# Troubleshooting

| Symptom | Check / next step |
|---|---|
| No adapter or doctor fails | Install current GPU drivers; run doctor locally; use `gpu-worker --adapter N doctor`; software adapters cannot verify |
| Enrollment rejected | Obtain a fresh code from your own dashboard; confirm `https://gpufy.xyz`; keep the generated token private |
| Hardware selection changed | Select the enrolled adapter or use the documented re-enrollment flow; do not edit identity claims to force a match |
| Local benchmark completed but no attestation | Local benchmark is self-reported; connect, request a real challenge, pass verification and publish evidence |
| Signed attempt shown as unpublished | Review and submit the wallet transaction; signing evidence is separate from onchain publication |
| Transaction confirmed but API not updated | Wait for confirmations/indexing, then compare contract state; avoid duplicate submissions |
| Passport expired or inactive | Inspect latest attestation expiry/revocation and node status; a cached token image is not validity evidence |
| SDK reports manifest mismatch | Confirm chain ID 4663 and four addresses; do not bypass the check |
| API/RPC unavailable | Respect rate limits and retry with backoff; do not substitute fabricated data |

Redact credentials and hardware identifiers before sharing diagnostics. Never share wallet keys or `config.json`.

[Documentation index](../README.md) · [Website](https://gpufy.xyz)
