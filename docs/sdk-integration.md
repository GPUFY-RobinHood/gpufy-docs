# SDK integration

![Integration layers](../assets/developer-integration.png)

Build and install [the standalone SDK](https://github.com/GPUFY-RobinHood/gpufy-sdk) locally; an npm publication is not claimed. Configure `apiUrl: "https://gpufy.xyz"` without the API suffix.

Use `getVerifiedGPUs`, `getGPU`, `getGPUReputation` and `getGPUAttestations` for indexed lookup. `verifyGPU` is an API-assembled trust view. `getAssuranceLevels` and `getCompatibility` expose current policy and coverage.

For direct reads, pass a viem chain definition, `contractsFromManifest(manifest, 4663)` and a public client or RPC URL. Use `getRegistryNode`, `getOnchainReputation`, `verifyAttestation` and `validatePassport`. The repository's `examples/read-mainnet.ts` is typechecked and performs read-only requests.

API-only results trust the API. Chain reads validate contract state through the configured RPC; signed claims still depend on the verifier. A missing report produces `reportHashMatches: null`, not proof that its bytes were inspected. Enforce report availability explicitly when required.

No wallet key, transaction signer, reward module or backend deployment is required for read-only integration.

[Documentation index](../README.md) · [Website](https://gpufy.xyz)
