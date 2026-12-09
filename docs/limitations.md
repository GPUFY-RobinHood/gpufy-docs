# Known limitations

- Experimental protocol; independent audit not completed.
- One verifier operator; no quorum-based attestation.
- No physical GPU identity or ownership guarantee. CPU impersonation and outsourced computation remain possible.
- Only Apple M5 / Metal has a calibrated profile and recorded real mainnet verification in the available evidence.
- NVIDIA/AMD and Windows/Linux paths are implemented but have no physical hardware validation claim.
- Timing includes service and network overhead; telemetry and local benchmark figures are self-reported.
- Public RPC availability and indexed API freshness can affect integration. Indexing delay does not itself invalidate a confirmed attestation.
- HARDWARE_ATTESTED, ONNX inference benchmarking and decentralized GPU rental are unavailable.
- Compute mining and GPUFY reward earning are live on Robinhood Chain Mainnet (chain ID 4663). Public reward claims open only after on-chain activation; current status is shown at https://gpufy.xyz/mining. Legacy virtual mining is disabled.
- No Windows binary validation, macOS notarization or published npm package is asserted.

Applications should request only the assurance they need, enforce expiry and report availability where required, and show uncertainty rather than silently promoting an unavailable metric or identity claim.

[Documentation index](../README.md) · [Website](https://gpufy.xyz)
