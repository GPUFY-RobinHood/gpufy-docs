# Quick start

Providers: install the [native worker](worker-installation.md), run `gpu-worker doctor`, connect a wallet at [the dashboard](https://gpufy.xyz/dashboard), enroll with your own one-time code, register onchain, connect the worker, request verification, then publish successful evidence and issue the passport. Review gas and benchmark consent at each step.

Developers can begin without a wallet:

```sh
curl --fail https://gpufy.xyz/api/v1/public/stats
curl --fail 'https://gpufy.xyz/api/v1/public/gpus?limit=5'
```

Use [the SDK guide](sdk-integration.md) for typed access or [the contract reference](smart-contracts.md) for direct reads. These GET requests do not sign, register, publish or pay for anything. Empty GPU lists are valid responses.

Before transacting, verify chain ID 4663 and compare the four addresses in [the deployment manifest](deployments.md).

[Documentation index](../README.md) · [Website](https://gpufy.xyz)
