# hooXpu-releases


# hooXpu

hooXpu is a CPU and NVIDIA GPU miner for **HiveOS and 64-bit Linux**. One download supports five coins, including five ways to mine two coins on the same GPU.

**[Download 2.0.1](https://htn.foztor.net/hooXpu-2.0.1.tar.gz)** · [Choose your setup](https://htn.foztor.net/#setup) · [Release notes](https://htn.foztor.net/#notes)

## Supported coins

| Coin | Algorithm | CPU | NVIDIA GPU | Dual GPU partners |
|---|---|:---:|:---:|---|
| Hoosat (HTN) | Hoohash v1.10 | ✓ | ✓ | MCA or XEL |
| PEPEPOW (PEPEW) | Hoohash v1.10 | ✓ | ✓ | MCA or XEL |
| Mercatura (MCA) | MercaHash V2 | ✓ | ✓ | HTN, PEPEW or PRL |
| Xelis (XEL) | XelisV3 | ✓ | ✓ | HTN or PEPEW |
| Pearl (PRL) | PearlHash | — | Blackwell only | MCA |

**Dual GPU** means two coins on **one card**. Choose HTN, PEPEW or PRL first, then select a compatible partner. Your CPU can also help mine the second coin.

Prefer separate devices? Use **split mining** to mine HTN or PEPEW on the GPU and MCA on the CPU.

We recommend **NVIDIA driver 580 or newer**. PRL requires an NVIDIA Blackwell GPU (RTX 50 series). XEL requires a Stratum pool.

## DevFee

| Coin | CPU | GPU |
|---|---:|---:|
| HTN / PEPEW | 1.5% | 2.0% |
| MCA / XEL | 1.0% | 1.0% |
| PRL | — | 1.0% |

## HiveOS

Choose **Custom** as the miner and enter `hooXpu` as the miner name. Paste this **pinned version** into **Installation URL**:

```text
https://htn.foztor.net/hooXpu-2.0.1.tar.gz
```

Your rig stays on 2.0.1 until you change the link. [Choose your coins](https://htn.foztor.net/#setup) to get the matching Flight Sheet settings.

## Linux

1. Download [hooXpu 2.0.1](https://htn.foztor.net/hooXpu-2.0.1.tar.gz) and extract it into a new folder.
2. Enter your wallet addresses and pools in `wallets.conf`. If needed, copy `wallets.conf.example` to `wallets.conf` first.
3. Open a terminal in that folder and run the command from the setup guide. For example, `./mine_htn_gpu.sh` mines HTN on the GPU only.

## Support

Email <foztor@foztor.net> with your hooXpu version, hardware, mining mode and any error messages. Remove wallet addresses and passwords from logs before sharing.

## Licensing

See the ISC-licensed [PRL solver](https://github.com/pushsoftnow/blackwell_pearl_miner). The [proprietary license](LICENSE.md) applies only to separate components expressly identified as covered by it. Open-source components retain their own licenses.

Copyright © 2026 [MattF42](https://github.com/MattF42) · <foztor@foztor.net>

https://htn.foztor.net/
