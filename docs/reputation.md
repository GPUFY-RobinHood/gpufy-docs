# Reputation

Reputation measures evidence and observed behavior, not GPU capability. Formula version 2 weights correctness 30%, uptime reliability 20%, performance confidence 15%, evidence quality 15%, hardware stability 10% and attestation freshness 10%.

Correctness and stability use smoothed counts; confidence grows with observation time and verification count. Recent failures incur a capped penalty; scores above 50 decay toward 50 after inactivity. Provisional scores are capped at 80. The score range is 0–100, with lower evidence ceilings while hardware attestation is unavailable.

The computation is offchain and an authorized updater records score, confidence and formula version in GPUReputation. Read `getReputation(nodeId)` for current onchain state or `/gpus/{id}/reputation` for indexed explanation and history. These sources may briefly differ while transactions confirm and indexing catches up.

A high reputation is not a hardware certificate, performance promise, financial guarantee or independent audit result. Check the current attestation and its assurance separately.

[Documentation index](../README.md) · [Website](https://gpufy.xyz)
