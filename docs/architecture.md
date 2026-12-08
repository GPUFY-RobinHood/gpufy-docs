# Architecture

![Verification flow](../assets/protocol-architecture.png)

Offchain: the provider enrolls a worker; the worker executes staged challenges and commits Merkle roots; the verification engine recomputes selected outputs and checks proofs and timing. Onchain: GPURegistry owns node registrations, GPUAttestation records signed evidence, GPUReputation records reputation and counters, and GPUPassport represents an attested registration.

Publication is explicit. A signed attempt is separate from a currently valid, confirmed attestation. A newer unpublished attempt must not erase older valid onchain evidence. API state is an indexed view and can lag confirmed chain state.

The public API is a query and provider-onboarding interface. The SDK may query it or perform direct contract reads. No database schema, internal deployment topology, administrative procedure or signing-key arrangement is needed to integrate.

[Documentation index](../README.md) · [Website](https://gpufy.xyz)
