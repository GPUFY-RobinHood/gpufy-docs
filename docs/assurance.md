# Assurance levels

| Level | Meaning | Limit |
|---|---|---|
| NONE (0) | No claim | No evidence |
| REGISTERED (1) | Onchain node exists | No hardware validation |
| SELF_REPORTED (2) | Provider committed metadata | Metadata may be false |
| COMPUTE_VALIDATED (3) | Sampled challenge results and proofs were correct | A CPU, other GPU or outsourced device may have done the work |
| PERFORMANCE_VALIDATED (4) | Correctness plus calibrated server-timed throughput and required evidence | Does not identify the physical device |
| HARDWARE_ATTESTED (5) | Reserved hardware-root-of-trust level | Unavailable; rejected by current contracts |

Only levels 3 and 4 can be recorded as current schema attestations. The only calibrated performance profile in the available implementation is Apple M5 / Metal. Profile coverage is exact, not a claim about all Apple Silicon, NVIDIA or AMD hardware.

Evidence includes exact GEMM/ARX/gather spot checks, server timing and profile matching, with optional history and stability evidence. The hardware-root-of-trust bit is reserved and rejected.

A fast CPU or outsourced GPU can still satisfy performance constraints. Applications must choose a minimum level and inspect review flags, expiry, revocation, node activity and verifier trust.

[Documentation index](../README.md) · [Website](https://gpufy.xyz)
