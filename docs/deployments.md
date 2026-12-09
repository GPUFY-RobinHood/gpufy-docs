# Mainnet deployment

Network: Robinhood Chain Mainnet. Chain ID: **4663**. Gas currency: **ETH**. Public RPC: `https://rpc.mainnet.chain.robinhood.com`. Explorer: [robinhoodchain.blockscout.com](https://robinhoodchain.blockscout.com).

| Contract | Robinhood Chain mainnet address |
|---|---|
| GPURegistry | [`0x8fB65F20e6fF8744c76809ef4ca4fCa2Cdd37f50`](https://robinhoodchain.blockscout.com/address/0x8fB65F20e6fF8744c76809ef4ca4fCa2Cdd37f50) |
| GPUAttestation | [`0x4F2aB75ef8ADE257f73D9E9a27D0A53b2426F86e`](https://robinhoodchain.blockscout.com/address/0x4F2aB75ef8ADE257f73D9E9a27D0A53b2426F86e) |
| GPUReputation | [`0x72d32B19d86b46Bcd6D07d3D82D9F7eBdaa439FB`](https://robinhoodchain.blockscout.com/address/0x72d32B19d86b46Bcd6D07d3D82D9F7eBdaa439FB) |
| GPUPassport | [`0x6C2feC772E2512A1eE9Ed19E0dDe9a409313AeAc`](https://robinhoodchain.blockscout.com/address/0x6C2feC772E2512A1eE9Ed19E0dDe9a409313AeAc) |

The deployment manifest is [deployments/4663.json](../deployments/4663.json). Attestation domain version 2, schema version 2. Independently check RPC chain ID before using a wallet or interpreting reads.

Compiler/source comparison evidence is bundled with the contracts repository. Explorer source verification is not claimed. Contract deployment does not remove experimental or unaudited status and does not imply a Robinhood partnership.

## GPUFY token and rewards

| Contract | Robinhood Chain mainnet address |
|---|---|
| GPUFY token ($GPUFY, launched through Pons) | [`0x1199daea307072b5c374331a9ab642ddb4a432fb`](https://robinhoodchain.blockscout.com/address/0x1199daea307072b5c374331a9ab642ddb4a432fb) |
| GPUFY Reward Distributor | [`0x84946E61bA47eB5789d929804fe370bcf0A9983e`](https://robinhoodchain.blockscout.com/address/0x84946E61bA47eB5789d929804fe370bcf0A9983e) |

The distributor has received 10,000,000 GPUFY in cumulative on-chain funding. Its current balance, allocated rewards and any pending treasury withdrawal are live values at `https://gpufy.xyz/api/v1/mining/pool`; reward program parameters are at `https://gpufy.xyz/api/v1/compute/rewards`. Compute mining and reward earning are live; public reward claims open only after on-chain activation, with current status at [gpufy.xyz/mining](https://gpufy.xyz/mining). These financial contracts are operated by the GPUfy service and are not part of this documentation package. The legacy `/api/v1/mining/config` virtual-profile configuration is deprecated and disabled; its values are not current reward economics.

[Documentation index](../README.md) · [Website](https://gpufy.xyz)
