# Threat model

The provider controls worker software and its reported hardware metadata. A malicious provider can use modified software, a CPU, a remote GPU or outsourced computation. Exact sampled correctness demonstrates work, not device identity; performance profiles only bound observed throughput.

The verifier operator is trusted to choose challenges, apply policy, measure timing and sign evidence honestly. There is no independent verifier quorum. A compromised authorized signer can issue fraudulent evidence within contract constraints. Key revocation and distrust affect validity but are not a substitute for independent verification.

Public RPCs and indexed APIs introduce availability, freshness and interpretation risk. Verify network, addresses, confirmation and expiry. Replay protection and domain separation reduce cross-challenge and cross-deployment replay, not verifier dishonesty. Duplicate fingerprints do not solve Sybil attacks.

Providers face workload, resource, temperature and credential risks; the worker applies validation, consent, interruption and resource limits. Applications must not treat self-reported telemetry or host timing as hardware attestation.

Contract tests and adversarial exercises are not an independent audit. Financial reward contracts are outside this public release. See [limitations](limitations.md) and [SECURITY.md](../SECURITY.md).

[Documentation index](../README.md) · [Website](https://gpufy.xyz)
