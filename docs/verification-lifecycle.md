# Verification lifecycle

The active suite is `gpufy-multistage-v2`, suite version 2. The worker executes exact FP32 GEMM using bounded integer inputs, then ARX and gather lane stages. Seeds for later stages are disclosed only after preceding commitments, limiting precomputation.

For each stage, the worker commits a Merkle root before selected outputs are requested. Sixteen samples per stage are checked by exact recomputation and Merkle proofs. Incorrect or incomplete samples fail verification. Timing is measured by the service, includes network overhead and cannot identify a physical GPU.

On success, the verifier signs an EIP-712 message containing a report hash, assurance level, evidence bits, timestamps and replay-protected identifiers. The provider publishes it onchain and pays gas. Confirmation makes it a public record; passport issuance is a separate transaction.

A newer pending or signed attempt is not proof of publication. A valid older attestation remains authoritative until expiry, revocation, distrust or node invalidity. Integrations should check confirmed chain validity, not infer it from a worker completion message.

[Documentation index](../README.md) · [Website](https://gpufy.xyz)
