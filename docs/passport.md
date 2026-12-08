# GPU Passport

GPUPassport is a non-transferable ERC-721 registration certificate with locked semantics. `tokenId = uint256(nodeId)`. It represents an attested registration, not physical GPU identity or ownership.

Mainnet issuance is permissionless: anyone may call `issue` using the node's latest valid attestation, but the token is minted to the attested provider. The certificate inherits attestation expiry. Providers pay transaction gas in the normal dashboard flow.

`status(tokenId)` returns `None`, `Valid`, `Expired`, `Revoked` or `NodeInactive`. The SDK maps these to `none`, `valid`, `expired`, `revoked`, `node_inactive`. Do not interpret token existence or a cached image as current validity.

Read the contract's `status` and relevant attestation, or use `validatePassport(nodeId)` with chain configuration. The public metadata route is `/api/v1/public/passport/{tokenId}`; hex node IDs are supported. Passport refresh after a new verification requires current valid evidence.

[Documentation index](../README.md) · [Website](https://gpufy.xyz)
