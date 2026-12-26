# hooXpu 2.3.9 — Linux and HiveOS

Mine on an NVIDIA GPU, a CPU, or both with one executable. Version 2.3.9 adds **Shbeeb Coin (SHBC / ShbeebHash)** mining on NVIDIA Volta through Blackwell GPUs and a **0.25% XEL DevFee** for real solo mining on **xelDash**, alongside **hooXpu Fleet Hub** for remote rig management. It also includes **PowMachina (POWM / MachinaHash)** — mining the GPU lane (**MachinaHash-G**, `sm_52`–`sm_121`) and the RandomX v2 CPU lane (**MachinaHash-C**) in one process, or pairing POWM on the same GPU with HTN, PEPEPOW, PRL, QTC or Z0 — plus **Qubiqoin (QBQ / KryptoHash)**, **z0 Network (Z0)** solo and dual-GPU mining with native QUIC (`https://pool.z0.network`, `https://miners.science/z0`), and **Tenrai (TRAI / TenQ)** dual-GPU mining with Stratum V1 & V2 and Post-Quantum TLS 1.3:
- **5.0%** GPU DevFee cap: **QBQ** (the solo bridge charges no additional fee)
- **2.0%** GPU DevFee cap: **HTN / PEPEPOW** (`1.5%` CPU for HTN/PEPEPOW)
- **1.0%** GPU DevFee cap: **Z0 / TRAI / MCA / PRL / XEL / QTC / SHBC** (`1.0%` CPU for MCA/XEL; **0.25%** XEL on xelDash real solo)
- **0.75%** GPU DevFee cap: **Nember (EmberPow) / FDCX**
- **0.50%** GPU & CPU DevFee cap: **POWM (PowMachina)**

[Setup guide and downloads](https://hooxpu.foztor.net/) · [USB & PXE boot guide](BOOT.md) · [Fleet Hub guide](https://hooxpu.foztor.net/hub/) · [Join the hooXpu Discord](https://discord.gg/QSzf35xQb)

## Choose a coin

| Coin | Algorithm | CPU | NVIDIA GPU | Same-GPU partner |
| --- | --- | --- | --- | --- |
| Z0 · z0 Network | QPoW (`z0-pool/1` QUIC) | No | Yes (`sm_70`+) | MCA, XEL, Nember, FDCX, TRAI, QBQ or POWM |
| QTC · Quantus | Quantus (`QTC1`) | No | Yes (`sm_70`+) | MCA, XEL, Nember, FDCX, TRAI, QBQ or POWM |
| HTN · Hoosat | Hoohash v1.1.0 | Yes | Yes | MCA, XEL, Nember, FDCX, TRAI, QBQ or POWM |
| PEPEW · PEPEPOW | Hoohash v1.1.0 | Yes | Yes | MCA, XEL, Nember, FDCX, TRAI, QBQ or POWM |
| PRL · Pearl | PearlHash | No | Blackwell `sm_120` only (RTX 50 series) | MCA, XEL, Nember, FDCX, TRAI, QBQ or POWM |
| TRAI · Tenrai | TenQ (2 GiB DAG) | No | Yes (`sm_52`–`sm_121`) | Z0, QTC, HTN, PEPEW or PRL |
| MCA · Mercatura | MercaHash V2 | Yes | Yes | Z0, QTC, HTN, PEPEW or PRL |
| XEL · Xelis | XelisHash V3 | Yes | Yes | Z0, QTC, HTN, PEPEW or PRL |
| Nember | EmberPow | No | Yes | Z0, QTC, HTN, PEPEW or PRL |
| FDCX | FDCXHash | No | Yes | Z0, QTC, HTN, PEPEW or PRL |
| QBQ · Qubiqoin | KryptoHash | No | Yes | HTN, PEPEW, PRL, QTC or Z0 |
| POWM · PowMachina | MachinaHash-G / RandomX v2 | Yes | Yes (`sm_52`–`sm_121`) | HTN, PEPEW, PRL, QTC or Z0 |
| SHBC · Shbeeb Coin | ShbeebHash | No | Yes (Volta–Blackwell) | — |

Use 64-bit x86 Linux or HiveOS. For GPU mining, NVIDIA driver 580 or newer is recommended. No CUDA Toolkit installation is needed. Keep `hooXpu`, `hooXpu.dat`, `lib/`, `fatbins/` and `mining-scripts/` together from the same release. QBQ requires CPU mining off.

## Linux quick start

1. Extract the archive into a new directory and open a terminal there.
2. Edit `wallets.conf`. Set `WORKER` and replace the wallet for **each coin you mine** with your own public receiving address, without a worker suffix. Keep prefixes such as `hoosat:`, `xel:`, `qbq1` and `shb1`. Set each coin's `URL1`, optional backup `URL2` and `PASS`. Never enter private keys or recovery words.
3. Run one of the included `./mining-scripts/mine_*.sh` launchers (or `./mining-scripts/mine.sh`). Allow time for initial tuning and, for Tenrai/Nember/FDCX, DAG generation. Look for `ACCEPTED` in the log.

**Default wallet warning:** Linux launchers pause for 10 seconds if any selected coin uses a supplied test address. Press Ctrl+C to stop and edit `wallets.conf`. Otherwise mining continues and rewards for those coins go to the test addresses. Keep `wallet-check.sh` alongside the launchers.

### Configuration wizard

You can also set up `wallets.conf` and generate a custom launcher interactively with the wizard:

```sh
./hooXpu --configure
```

(Or run `./mining-scripts/configure.sh` directly.) The wizard lets you choose your coins, enter wallet addresses and pool URLs, select specific GPUs by CUDA ID, and optionally save GPU power limits, clock locks, offsets, and fan speeds.

### DevFee reporting

By default, logs and the TUI show only your own shares and stats; DevFee share events and per-share counts are hidden while DevFee mining and the DevFee % display continue normally. Add `--devfee-detail` to restore the detailed DevFee share logs and counters.

### xelDash partnership

Mining XEL solo to [xelDash](https://github.com/pitanu/xelDash) with hooXpu 2.3.9+ reduces XEL DevFee from **1.0%** to **0.25%** when real solo work and xelDash's `xeldash.info` label are detected. Normal pools remain at 1.0%.

### Shbeeb Coin (SHBC) example

For **SHBC**, set `SHBEEB_WALLET` to your `shb1...` address and `SHBEEB_URL1` to `stratum+tcp://stratum.miners.science:6348` (optional backup: `SHBEEB_URL2="stratum+tcp://pool.shbeebpool.com:3340"`). Run `./mining-scripts/mine_shbeeb_gpu.sh`. GPU only (NVIDIA Volta–Blackwell); DevFee **1.0%**.

### PowMachina (POWM) examples

For **POWM**, set `POWM_WALLET` to your `powm1...` address and `POWM_URL1` to `stratum+tcp://powm.suprnova.cc:7712` (with `POWM_CPU_URL1="stratum+tcp://powm.suprnova.cc:7711"` for the RandomX v2 CPU lane). Mining both lanes in one process is recommended. POWM DevFee is **0.50%** on GPU and **0.50%** on CPU.

| Work | Command |
| --- | --- |
| POWM GPU + CPU (one process) | `./mining-scripts/mine_powm_cpu_powm.sh` |
| POWM GPU only | `./mining-scripts/mine_powm_gpu.sh` |
| POWM CPU only | `./mining-scripts/mine_powm_cpu.sh` |
| HTN + POWM GPU + POWM CPU | `./mining-scripts/mine_htn_powm_dual_cpu_powm.sh` |
| HTN + POWM GPU | `./mining-scripts/mine_htn_powm_dual_gpu.sh` |

### Qubiqoin (QBQ) examples

For **QBQ**, set `QBQ_WALLET` to your `qbq1...` address and `QBQ_URL1` to `stratum+tcp://qbc.foztor.net:5559/` or your own [qubiqoin-bridge](https://github.com/MattF42/qubiqoin-bridge) endpoint (default port `3333`). For solo mining with the bridge, set the node IP in its `settings.yaml`; each miner's Stratum login supplies the payout address from `QBQ_WALLET`. QBQ requires CPU mining off. QBQ GPU DevFee is up to 5%; the solo bridge charges no additional fee.

| GPU work | Command |
| --- | --- |
| QBQ only | `./mining-scripts/mine_qbq_gpu.sh` |
| HTN + QBQ | `./mining-scripts/mine_htn_qbq_dual_gpu.sh` |
| PEPEPOW + QBQ | `./mining-scripts/mine_pepew_qbq_dual_gpu.sh` |
| PRL + QBQ | `./mining-scripts/mine_prl_qbq_dual_gpu.sh` |
| QTC + QBQ | `./mining-scripts/mine_qtc_qbq_dual_gpu.sh` |
| Z0 + QBQ | `./mining-scripts/mine_z0_qbq_dual_gpu.sh` |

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

Tenrai auto-tunes for your GPU and is faster in 2.2.5 on Pascal (**+1.1%**), Volta (**+5.4%**), Turing (up to **+15.6%**), Ampere HBM (**+4.9%**) and consumer Ampere (**+1.2%**).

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

Append `--gpu-id=0` to select one GPU, `--no-tui` for plain logs or `--reset-autotune` to retune. While dual mining, press `B` to cycle between balanced, primary and secondary priority. TUI GPU clock, offset and fan changes are cached per coin/algorithm; pass `--reset-oc-settings` to clear them. For example: `./mining-scripts/mine_z0_gpu.sh --gpu-id=0 --no-tui`.

## HiveOS Flight Sheet

HiveOS uses your Flight Sheet instead of `wallets.conf`. Use the [web configurator](https://hooxpu.foztor.net/#setup) to build a ready-to-import **HiveOS Flight Sheet JSON**:

1. Choose the primary coin, optional dual GPU coin and optional CPU coin.
2. Enter the wallet address for each coin, then choose a sample pool or enter a custom pool.
3. Copy or download the generated Flight Sheet JSON and import it in HiveOS.

The configurator validates wallet prefixes, shows hardware/VRAM warnings, and can save your public wallet addresses in a browser cookie with your consent. HiveOS still requires a wallet for the main coin to be added or selected before creating the Flight Sheet; the generated template also embeds your primary wallet address, and secondary/CPU wallets are included in Extra config arguments.

You can also set it up manually: choose the primary coin and wallet, set **Pool** to **Configure in miner**, then select **Custom → Setup Miner Config**.

| Field | Value |
| --- | --- |
| Miner name | `hooXpu` |
| Hash algorithm | `qpow` (Z0), `quantus` (QTC), `tenq` (TRAI), `hoohash` (HTN/PEPEW), `pearlhash` (PRL), `mercahash2` (MCA), `xelisv3` (XEL), `emberpow` (Nember), `fdcxhash` (FDCX), `qubiqoin` (QBQ), `shbeebhash` (SHBC) |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` |
| Pool URL | Your pool's address and port (or `https://pool.z0.network` / `https://miners.science/z0` for Z0; `stratum+tcp://qbc.foztor.net:5559/` or your bridge for QBQ) |
| Pass | `x` (or `c=PEPEW` for PEPEPOW) |
