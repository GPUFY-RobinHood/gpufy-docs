# GPU registration

A provider connects its wallet with SIWE and creates a node draft at the dashboard. The worker registers that draft with a one-time enrollment code, submitting a public hardware profile and a digest derived locally from device identifiers. The worker never asks for the wallet private key.

The dashboard obtains the metadata commitment and fingerprint hash needed for `GPURegistry.register(bytes32,bytes32)`. The wallet signs and pays gas for registration. The contract generates `nodeId = keccak256(abi.encode(chainId, registry, provider, providerNonce))` and emits NodeRegistered. A node ID is a registration identifier, not a GPU serial or identity certificate.

The metadata commitment is SHA-256 of canonical profile JSON. Raw serials, MAC addresses and PCI UUIDs are not sent; a local digest is server-peppered before the onchain fingerprint commitment. Duplicate-fingerprint rejection deters simple duplicate registrations, not Sybil attacks or falsified hardware claims.

Do not publish enrollment codes, worker configuration, fingerprints or diagnostic output containing private machine details. Use a new code from the dashboard when recovering an enrollment.

[Documentation index](../README.md) · [Website](https://gpufy.xyz)
