# Worker installation

Install from the [worker repository](https://github.com/GPUFY-RobinHood/gpufy-worker); its README contains platform-specific commands. Python 3.10+ and a usable physical GPU backend are required.

```sh
git clone https://github.com/GPUFY-RobinHood/gpufy-worker.git
cd gpufy-worker
python3 -m venv .venv
. .venv/bin/activate
python -m pip install .
gpu-worker doctor
gpu-worker register --api https://gpufy.xyz --code YOUR_ONE_TIME_CODE
gpu-worker connect
```

These are POSIX shell commands; use the PowerShell activation commands in the worker README on Windows. Do not run registration with an example code. Obtain a fresh code from your own authenticated dashboard.

Apple M5 on macOS/Metal has real mainnet evidence. Other Apple devices are not automatically performance-profiled. NVIDIA/AMD paths and Windows/Linux backends are implemented but not physically validated in the available evidence. CPU/software adapters are refused for verification. No validated Windows executable or notarized macOS binary is claimed.

`doctor` runs local exactness checks. `benchmark` and `calibrate` are local measurements, not published attestations. `connect --yes` grants automatic challenge consent. Keep the worker token private; use `disconnect` to revoke it.

[Documentation index](../README.md) · [Website](https://gpufy.xyz)
