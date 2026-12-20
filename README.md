# hooXpu 2.2.3 — Linux and HiveOS

Mine on an NVIDIA GPU, a CPU, or both with one executable. Version 2.2.3 adds **z0 Network (Z0)** solo and dual-GPU mining with native QUIC (`https://pool.z0.network`, `https://miners.science/z0`) and pairs **Tenrai (TRAI / TenQ)** (introduced in 2.2.2 with Stratum V1 & V2 and Post-Quantum TLS 1.3) as a secondary dual-GPU coin alongside `Z0`, `QTC`, `HTN`, `PEPEW`, and `PRL`:
- **2.0%** GPU DevFee cap: **HTN / PEPEPOW / QTC** (`1.5%` CPU for HTN/PEPEPOW)
- **1.0%** GPU DevFee cap: **Z0 / TRAI / MCA / PRL / XEL** (`1.0%` CPU for MCA/XEL)
- **0.75%** GPU DevFee cap: **Nember (EmberPow) / FDCX**

[Setup guide and downloads](https://hooxpu.foztor.net/) · [Join the hooXpu Discord](https://discord.gg/QSzf35xQb)

## Choose a coin

| Coin | Algorithm | CPU | NVIDIA GPU | Same-GPU partner |
| --- | --- | --- | --- | --- |
| Z0 · z0 Network | QPoW (`z0-pool/1` QUIC) | No | Yes (`sm_70`+) | MCA, XEL, Nember, FDCX or TRAI |
| QTC · Quantus | Quantus (`QTC1`) | No | Yes (`sm_70`+) | MCA, XEL, Nember, FDCX or TRAI |
| HTN · Hoosat | Hoohash v1.1.0 | Yes | Yes | MCA, XEL, Nember, FDCX or TRAI |
| PEPEW · PEPEPOW | Hoohash v1.1.0 | Yes | Yes | MCA, XEL, Nember, FDCX or TRAI |
| PRL · Pearl | PearlHash | No | Blackwell `sm_120` only (RTX 50 series) | MCA, XEL, Nember, FDCX or TRAI |
| TRAI · Tenrai | TenQ (2 GiB DAG) | No | Yes (`sm_52`–`sm_121`) | Z0, QTC, HTN, PEPEW or PRL |
| MCA · Mercatura | MercaHash V2 | Yes | Yes | Z0, QTC, HTN, PEPEW or PRL |
| XEL · Xelis | XelisHash V3 | Yes | Yes | Z0, QTC, HTN, PEPEW or PRL |
| Nember | EmberPow | No | Yes | Z0, QTC, HTN, PEPEW or PRL |
| FDCX | FDCXHash | No | Yes | Z0, QTC, HTN, PEPEW or PRL |

Use 64-bit x86 Linux or HiveOS. For GPU mining, NVIDIA driver 580 or newer is recommended. No CUDA Toolkit installation is needed. Keep `hooXpu`, `hooXpu.dat`, `lib/`, `fatbins/` and `mining-scripts/` together from the same release.

## Linux quick start

1. Extract the archive into a new directory and open a terminal there.
2. Edit `wallets.conf`. Set `WORKER` and replace the wallet for **each coin you mine** with your own public receiving address, without a worker suffix. Keep `hoosat:` and `xel:` prefixes. Set each coin's `URL1`, optional backup `URL2` and `PASS`. Never enter private keys or recovery words.
3. Run one of the included `./mining-scripts/mine_*.sh` launchers (or `./mining-scripts/mine.sh`). Allow time for initial tuning and, for Tenrai/Nember/FDCX, DAG generation. Look for `ACCEPTED` in the log.

**Default wallet warning:** Linux launchers pause for 10 seconds if any selected coin uses a supplied test address. Press Ctrl+C to stop and edit `wallets.conf`. Otherwise mining continues and rewards for those coins go to the test addresses. Keep `wallet-check.sh` alongside the launchers.

### Configuration wizard

You can also set up `wallets.conf` and generate a custom launcher interactively with the wizard:

```sh
./hooXpu --configure
```

(Or run `./mining-scripts/configure.sh` directly.) The wizard lets you choose your coins, enter wallet addresses and pool URLs, select specific GPUs by CUDA ID, and optionally save GPU power limits, clock locks, offsets, and fan speeds.

### z0 Network (Z0) & Quantus (QTC) examples

For **Z0**, set `Z0_WALLET` to your `z01...` address and `Z0_URL1` to a native QUIC pool (`https://pool.z0.network` or `https://miners.science/z0`). For **QTC**, set `QTC_WALLET` and `QTC_URL1` (e.g. `stratum+tcps://quantus.suprnova.cc:7074`). For dual mining, also set the secondary coin's wallet and pool.

| GPU work | Command |
| --- | --- |
| Z0 only | `./mining-scripts/mine_z0_gpu.sh` |
| Z0 + MCA | `./mining-scripts/mine_z0_mca_dual_gpu.sh` |
| Z0 + XEL | `./mining-scripts/mine_z0_xel_dual_gpu.sh` |
| Z0 + Nember | `./mining-scripts/mine_z0_ember_dual_gpu.sh` |
| Z0 + FDCX | `./mining-scripts/mine_z0_fdcx_dual_gpu.sh` |
| Z0 + TRAI | `./mining-scripts/mine_z0_trai_dual_gpu.sh` |
| QTC only | `./mining-scripts/mine_qtc_gpu.sh` |
| QTC + MCA | `./mining-scripts/mine_qtc_mca_dual_gpu.sh` |
| QTC + XEL | `./mining-scripts/mine_qtc_xel_dual_gpu.sh` |
| QTC + Nember | `./mining-scripts/mine_qtc_ember_dual_gpu.sh` |
| QTC + FDCX | `./mining-scripts/mine_qtc_fdcx_dual_gpu.sh` |
| QTC + TRAI | `./mining-scripts/mine_qtc_trai_dual_gpu.sh` |

### Tenrai (TRAI) & other mining modes

| Example | Command |
| --- | --- |
| TRAI on GPU only | `./mining-scripts/mine_trai_gpu.sh` |
| HTN + TRAI on GPU, CPU off | `./mining-scripts/mine_htn_trai_dual_gpu.sh` |
| PEPEPOW + TRAI on GPU, CPU off | `./mining-scripts/mine_pepew_trai_dual_gpu.sh` |
| PRL + TRAI on GPU, CPU off | `./mining-scripts/mine_prl_trai_dual_gpu.sh` |
| HTN on CPU and GPU | `./mining-scripts/mine_htn_xpu.sh` |
| MCA on CPU only | `./mining-scripts/mine_mca_cpu.sh` |
| XEL on GPU only | `./mining-scripts/mine_xel_gpu.sh` |
| Nember on GPU only | `./mining-scripts/mine_ember_gpu.sh` |
| FDCX on GPU only | `./mining-scripts/mine_fdcx_gpu.sh` |
| HTN on GPU, MCA on CPU | `./mining-scripts/mine_htn_mca_split.sh` |
| HTN + XEL on GPU, CPU off | `./mining-scripts/mine_htn_xel_dual_gpu.sh` |
| HTN + MCA on GPU, MCA on CPU | `./mining-scripts/mine_htn_mca_dual_xpu.sh` |

Append `--gpu-id=0` to select one GPU, `--no-tui` for plain logs or `--reset-autotune` to retune. For example: `./mining-scripts/mine_z0_gpu.sh --gpu-id=0 --no-tui`.

## HiveOS Flight Sheet

HiveOS uses your Flight Sheet instead of `wallets.conf`. Use the [web configurator](https://hooxpu.foztor.net/#setup) to generate your **Extra config arguments**, or choose the primary coin and wallet, set **Pool** to **Configure in miner**, then select **Custom → Setup Miner Config**.

| Field | Value |
| --- | --- |
| Miner name | `hooXpu` |
| Hash algorithm | `qpow` (Z0), `quantus` (QTC), `tenq` (TRAI), `hoohash` (HTN/PEPEW), `pearl` (PRL), `mercahash` (MCA), `xelishashv3` (XEL), `emberpow` (Nember), `fdcx` (FDCX) |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` |
| Pool URL | Your pool's address and port (or `https://pool.z0.network` / `https://miners.science/z0` for Z0) |
| Pass | `x` (or `c=PEPEW` for PEPEPOW) |
