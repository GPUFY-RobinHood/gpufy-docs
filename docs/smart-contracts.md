# Smart contract reference

The [contracts repository](https://github.com/GPUFY-RobinHood/gpufy-contracts) contains the four exact core sources, their ABIs, regression/security tests and pinned dependency source. Compiler: Solidity 0.8.28, Cancun, optimizer 200 runs.

| Contract | Key writes | Key reads |
|---|---|---|
| GPURegistry | register, updateMetadata, deactivate | getNode, providerOf, isActive |
| GPUAttestation | attest; authorized revoke/distrust | getAttestation, latestAttestation, isValid |
| GPUReputation | authorized updateScore / verification reporting | getReputation |
| GPUPassport | issue; authorized revoke | getPassport, status, tokenURI |

Use exported ABI signatures rather than reconstructing tuple layouts. The access-controlled administrative functions are visible in public contract source; private operational procedures are not part of this documentation.

See [deployment addresses](deployments.md). No deployment script, transaction key or financial implementation is included. Explorer address links do not mean explorer source verification has been confirmed.

[Documentation index](../README.md) · [Website](https://gpufy.xyz)
