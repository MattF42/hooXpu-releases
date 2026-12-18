# hooXpu 2.2.1 — Linux and HiveOS

Mine on an NVIDIA GPU, a CPU, or both with one executable. Version 2.2.1 adds **Quantus (QTC)** solo and dual-GPU mining across `sm_70`–`sm_120` (Volta through Blackwell) with a **2.0%** GPU DevFee cap, alongside **FDCX** (`0.75%`), **Nember (EmberPow)** (`0.75%`), **HTN/PEPEPOW** (`2.0%` GPU / `1.5%` CPU), and **MCA/PRL/XEL** (`1.0%`).

[Setup guide and downloads](https://hooxpu.foztor.net/) · [Join the hooXpu Discord](https://discord.gg/QSzf35xQb)

## Choose a coin

| Coin | Algorithm | CPU | NVIDIA GPU | Same-GPU partner |
| --- | --- | --- | --- | --- |
| QTC · Quantus | Quantus (`QTC1`) | No | Yes (`sm_70`+) | MCA, XEL, Nember or FDCX |
| HTN · Hoosat | Hoohash v1.1.0 | Yes | Yes | MCA, XEL, Nember or FDCX |
| PEPEW · PEPEPOW | Hoohash v1.1.0 | Yes | Yes | MCA, XEL, Nember or FDCX |
| PRL · Pearl | PearlHash | No | Blackwell `sm_120` only (RTX 50 series) | MCA, XEL, Nember or FDCX |
| MCA · Mercatura | MercaHash V2 | Yes | Yes | QTC, HTN, PEPEW or PRL |
| XEL · Xelis | XelisHash V3 | Yes | Yes | QTC, HTN, PEPEW or PRL |
| Nember | EmberPow | No | Yes | QTC, HTN, PEPEW or PRL |
| FDCX | FDCXHash | No | Yes | QTC, HTN, PEPEW or PRL |

Use 64-bit x86 Linux or HiveOS. For GPU mining, NVIDIA driver 580 or newer is recommended. No CUDA Toolkit installation is needed. Keep `hooXpu`, `hooXpu.dat`, `lib/`, `fatbins/` and `mining-scripts/` together from the same release.

## Linux quick start

1. Extract the archive into a new directory and open a terminal there.
2. Edit `wallets.conf`. Set `WORKER` and replace the wallet for **each coin you mine** with your own public receiving address, without a worker suffix. Keep `hoosat:` and `xel:` prefixes. Set each coin's `URL1`, optional backup `URL2` and `PASS`. Never enter private keys or recovery words.
3. Run one of the included `./mining-scripts/mine_*.sh` launchers (or `./mining-scripts/mine.sh`). Allow time for initial tuning and, for Nember/FDCX, DAG generation. Look for `ACCEPTED` in the log.

**Default wallet warning:** Linux launchers pause for 10 seconds if any selected coin uses a supplied test address. Press Ctrl+C to stop and edit `wallets.conf`. Otherwise mining continues and rewards for those coins go to the test addresses. Keep `wallet-check.sh` alongside the launchers.

### Configuration wizard

You can also set up `wallets.conf` and generate a custom launcher interactively with the wizard:

```sh
./hooXpu --configure
```

(Or run `./mining-scripts/configure.sh` directly.) The wizard lets you choose your coins, enter wallet addresses and pool URLs, select specific GPUs by CUDA ID, and optionally save GPU power limits, clock locks, offsets, and fan speeds.

### Quantus (QTC) examples

Set `QTC_WALLET` to your Quantus address, `QTC_URL1` (e.g. `stratum+tcps://quantus.suprnova.cc:7074`), and optional `QTC_URL2`. For dual mining, also set the secondary coin's wallet and pool.

| GPU work | Command |
| --- | --- |
| QTC only | `./mining-scripts/mine_qtc_gpu.sh` |
| QTC + MCA | `./mining-scripts/mine_qtc_mca_dual_gpu.sh` |
| QTC + XEL | `./mining-scripts/mine_qtc_xel_dual_gpu.sh` |
| QTC + Nember | `./mining-scripts/mine_qtc_ember_dual_gpu.sh` |
| QTC + FDCX | `./mining-scripts/mine_qtc_fdcx_dual_gpu.sh` |

### Other mining modes

| Example | Command |
| --- | --- |
| HTN on CPU and GPU | `./mining-scripts/mine_htn_xpu.sh` |
| MCA on CPU only | `./mining-scripts/mine_mca_cpu.sh` |
| XEL on GPU only | `./mining-scripts/mine_xel_gpu.sh` |
| Nember on GPU only | `./mining-scripts/mine_ember_gpu.sh` |
| FDCX on GPU only | `./mining-scripts/mine_fdcx_gpu.sh` |
| HTN on GPU, MCA on CPU | `./mining-scripts/mine_htn_mca_split.sh` |
| HTN + XEL on GPU, CPU off | `./mining-scripts/mine_htn_xel_dual_gpu.sh` |
| HTN + MCA on GPU, MCA on CPU | `./mining-scripts/mine_htn_mca_dual_xpu.sh` |

Append `--gpu-id=0` to select one GPU, `--no-tui` for plain logs or `--reset-autotune` to retune. For example: `./mining-scripts/mine_qtc_gpu.sh --gpu-id=0 --no-tui`.

## HiveOS Flight Sheet

HiveOS uses your Flight Sheet instead of `wallets.conf`. Use the [web configurator](https://hooxpu.foztor.net/#setup) to generate your **Extra config arguments**, or choose the primary coin and wallet, set **Pool** to **Configure in miner**, then select **Custom → Setup Miner Config**.

| Field | Value |
| --- | --- |
| Miner name | `hooXpu` |
| Hash algorithm | `quantus` (QTC), `hoohash` (HTN/PEPEW), `pearl` (PRL), `mercahash` (MCA), `xelishashv3` (XEL), `emberpow` (Nember), `fdcx` (FDCX) |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` |
| Pool URL | Your pool's address and port (optional backup on line 2) |
| Pass | `x` (or `c=PEPEW` for PEPEPOW) |
