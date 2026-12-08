# Onchain attestation

The EIP-712 domain is `{ name: "GPUfyAttestation", version: "2", chainId: 4663, verifyingContract: GPUAttestation }`. `attestationId` is the typed-data digest.

Fields: nodeId, provider, challengeId, suiteVersion, reportHash, performanceScore, assuranceLevel, evidence, verifier, issuedAt, expiresAt and nonce. The contract verifies signer authorization, provider/node binding, active registration, unused challenge and nonce, timestamp/validity limits, score bounds and supported assurance evidence.

Anyone may submit a valid signed attestation. An unsigned report, signed attempt or successful worker message alone is not a recorded attestation. Read `getAttestation`, `latestAttestation` and `isValid`.

`reportHash = keccak256(utf8(canonicalJSON(report)))`. Canonical JSON recursively sorts object keys and removes insignificant whitespace. The public API serves report content when available. Missing content prevents report-hash confirmation even if contract validity is true.

Expiry, revocation, inactive nodes and applicable verifier distrust can invalidate evidence. EIP-712 domain version 1 signatures do not verify against this deployment.

[Documentation index](../README.md) · [Website](https://gpufy.xyz)
