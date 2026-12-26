# hooXpu USB & PXE Boot

Boot hooXpu 2.3.9 without installing Linux. The UEFI USB image and diskless PXE/iPXE bundle include Linux 6.12 LTS, NVIDIA 580 drivers, and the verified hooXpu 2.3.9 runtime in read-only SquashFS layers. Full guide: [hooxpu.foztor.net/boot](https://hooxpu.foztor.net/boot/).

Disable **Secure Boot** in the motherboard firmware. Both modes require 64-bit x86 UEFI and a wired Ethernet connection for the first boot/updates.

## Downloads

| Bundle | Download | Notes |
| --- | --- | --- |
| **USB image** (2.3.9) | [`hooxpu-usb-2.3.9.img.gz`](https://hooxpu.foztor.net/hooxpu-usb-2.3.9.img.gz) | ~392 MiB gzip; decompresses to a 1 GiB raw disk image. |
| **PXE/iPXE bundle** (2.3.9) | [`hooxpu-pxe-2.3.9.tar.gz`](https://hooxpu.foztor.net/hooxpu-pxe-2.3.9.tar.gz) | ~25 MiB tar.gz with `vmlinuz`, `initrd-loader.cpio.gz`, iPXE scripts and a dnsmasq example. |
| **hooXpu release** (2.3.9) | [`hooXpu-2.3.9.tar.gz`](https://hooxpu.foztor.net/hooXpu-2.3.9.tar.gz) | Standard miner tarball for existing Linux / HiveOS installs. |

## USB boot

Extract the gzip to a raw image and write it directly to the USB device. **This erases the target device.** Use a stick of at least 2 GiB.

```sh
curl -LO https://hooxpu.foztor.net/hooxpu-usb-2.3.9.img.gz
gunzip -c hooxpu-usb-2.3.9.img.gz > hooxpu-usb-2.3.9.img

# Replace /dev/sdX with the USB device (check with lsblk first):
sudo dd if=hooxpu-usb-2.3.9.img of=/dev/sdX bs=4M status=progress conv=fsync
sync
```

The image has three GPT partitions:

| Partition | Label | Contents |
| --- | --- | --- |
| 1 (~64 MiB) | `ESP` | FAT32 UEFI boot (GRUB `BOOTX64.EFI`), `/hooxpu.conf`, `/authorized_keys`. |
| 2 (~768 MiB) | `HOOXPU_CACHE` | ext4 cache with kernel, stage-1 initrd, SquashFS layers and signed channel manifests. |
| 3 (~191 MiB) | `HOOXPU_DATA` | Optional persistent state (SSH host key, node ID, overlay, autotune/OC caches). |

Select the USB stick's **UEFI** boot entry. By default it verifies the signed release manifest, checks cached layers, and starts `./hooXpu --fleet-lan --fleet-no-auth --fleet-allow-pool`. Logs are mirrored to `tty0` and `ttyS0` at 115200 baud.

### USB configuration (`/hooxpu.conf`)

Mount the ESP partition, edit `/hooxpu.conf`, then unmount safely. The loader reads it on every boot:

```ini
HOOXPU_CHANNEL=release
HOOXPU_AUTO_UPDATE=1
HOOXPU_SSH=1
HOOXPU_SSH_PUBKEY_FILE=/run/hooxpu/esp/authorized_keys
HOOXPU_WATCHDOG=1

./hooXpu --fleet-lan --fleet-no-auth --fleet-allow-pool
```

- `HOOXPU_CHANNEL=release` or `test` selects the update channel.
- `HOOXPU_AUTO_UPDATE=0` pins the stick to verified cached layers and disables kexec switching.
- `HOOXPU_SSH=1` starts Dropbear. Add public keys one per line to `/authorized_keys` on the ESP for key-only SSH.
- `HOOXPU_WATCHDOG=0` disables the hardware watchdog.
- Static IPv4: add `HOOXPU_IP=192.168.1.50 HOOXPU_PREFIX=24 HOOXPU_GATEWAY=192.168.1.1 HOOXPU_DNS=192.168.1.1` on one line before the command. DHCP is the default.
- Remote Fleet Hub: set `HOOXPU_FLEET_SECRET=...` and use `./hooXpu --fleet-join https://foztor.net --fleet-allow-pool`.

`/hooxpu.conf` is plaintext on the ESP; do not store secrets on untrusted sticks.

## PXE / iPXE boot

The diskless bundle boots without writing to local disk. iPXE loads the kernel and stage-1 initrd; stage-1 fetches the signed manifest and verifies/downloads the SquashFS layers into a RAM cache.

```sh
curl -LO https://hooxpu.foztor.net/hooxpu-pxe-2.3.9.tar.gz
tar xzf hooxpu-pxe-2.3.9.tar.gz
ls hooxpu-pxe-2.3.9/
# vmlinuz  initrd-loader.cpio.gz  hooxpu-release.ipxe  hooxpu-test.ipxe
# dnsmasq-hooxpu.conf.example
```

Requirements:

- **4 GiB RAM minimum** on the rig (1 GiB `tmpfs` cache plus kernel/overlay).
- PXE-capable wired NIC and **UEFI network boot** enabled (Legacy BIOS uses `undionly.kpxe`).
- Debian/Ubuntu (or similar) LAN server with `dnsmasq` and `ipxe`, on the same L2 subnet as the rigs.
- Working DNS + HTTPS from the rig to `hooxpu-api.foztor.net`.
- Disabled **Secure Boot**.

Nothing persists across a reboot; Fleet node identity and Dropbear SSH host key are derived deterministically from the NIC MAC + SMBIOS UUID. A cold boot downloads ~355 MiB of compressed layers.

### ProxyDHCP + dnsmasq setup

```sh
sudo apt-get update
sudo apt-get install -y dnsmasq ipxe
sudo systemctl stop dnsmasq

sudo mkdir -p /srv/tftp
sudo cp hooxpu-pxe-2.3.9/* /srv/tftp/
sudo cp /usr/lib/ipxe/ipxe.efi /usr/lib/ipxe/undionly.kpxe /srv/tftp/
sudo chown -R root:root /srv/tftp
sudo chmod 0755 /srv/tftp
sudo chmod 0644 /srv/tftp/*
```

Create `/etc/dnsmasq.d/hooxpu-pxe.conf` (replace `192.168.1.0` with your rig subnet):

```ini
port=0
dhcp-range=192.168.1.0,proxy
enable-tftp
tftp-root=/srv/tftp

dhcp-match=set:uefi64,option:client-arch,7
dhcp-match=set:uefi64,option:client-arch,9
dhcp-match=set:bios,option:client-arch,0
dhcp-userclass=set:ipxe,iPXE

# Pass 1: firmware PXE loads iPXE over TFTP
dhcp-boot=tag:!ipxe,tag:uefi64,ipxe.efi
dhcp-boot=tag:!ipxe,tag:bios,undionly.kpxe

# Pass 2: iPXE runs the boot script over TFTP
dhcp-boot=tag:ipxe,hooxpu-release.ipxe
```

For the test channel, point pass 2 at `hooxpu-test.ipxe`. Validate and start dnsmasq:

```sh
sudo dnsmasq --test
sudo systemctl enable --now dnsmasq
sudo ufw allow 67/udp
sudo ufw allow 69/udp
sudo ufw allow 4011/udp
```

For nftables/iptables allow `udp dport 67`, `udp dport 69`, and `udp dport 4011`. Stock `ipxe.efi` has no HTTPS support; keep the TFTP pass-2 flow above as the default. Stage-1 still fetches and verifies every manifest and SquashFS layer over HTTPS.

## Boot options

USB settings live in `/hooxpu.conf`; PXE uses equivalent kernel command-line options in the iPXE script.

| Option | USB `/hooxpu.conf` | PXE kernel cmdline |
| --- | --- | --- |
| Mode / channel | `HOOXPU_CHANNEL=release` | `hooxpu.mode=pxe hooxpu.channel=release` |
| Test channel | `HOOXPU_CHANNEL=test` | `hooxpu.channel=test` |
| Manifest URL override | — | `hooxpu.manifest=<https-url>` |
| SSH | `HOOXPU_SSH=1` | `hooxpu.ssh=1` |
| SSH public key URL | `HOOXPU_SSH_PUBKEY_URL=<url>` | `hooxpu.ssh_pubkey_url=<url>` |
| Watchdog | `HOOXPU_WATCHDOG=0\|1` | `hooxpu.watchdog=0\|1` |
| Miner arguments | command line after environment lines | `hooxpu.args=<base64-args>` |
| Disable kexec switch | `HOOXPU_AUTO_UPDATE=0` or `hooxpu.kexec=0` | kexec not used in PXE mode |

When `hooxpu.args` is omitted on PXE, the default is `--fleet-lan --fleet-no-auth --fleet-allow-pool`. Base64-encode custom arguments without newlines:

```sh
ARGS=$(printf '%s' '--fleet-lan --fleet-allow-pool' | base64 -w0)
# append to the kernel line in /srv/tftp/hooxpu-release.ipxe:
# hooxpu.args=$ARGS
```

## Updates, SSH & troubleshooting

- **Signed channels:** the loader verifies `https://hooxpu-api.foztor.net/runtime/<channel>.json` and its Ed25519 signature, then checks every layer's SHA-256 and size.
- **USB updates:** cached layers are reused; normally only the ~25 MiB miner layer downloads on a release. `HOOXPU_AUTO_UPDATE=0` boots verified cached layers offline.
- **kexec:** USB auto-update can switch to a newer kernel via `kexec_file_load`; set `hooxpu.kexec=0` to disable. PXE does not use kexec.
- **SSH:** set `HOOXPU_SSH=1` (USB) or `hooxpu.ssh=1` (PXE) and connect with `ssh root@<rig-ip>`. USB keeps the host key in `HOOXPU_DATA`; PXE derives a deterministic host key from NIC MAC + DMI UUID.
- **USB won't boot:** disable Secure Boot, select the UEFI USB entry, write the decompressed raw image, use a ≥2 GiB stick.
- **PXE issues:** check `tftp-root=/srv/tftp`, permissions, `enable-tftp`, `dhcp-userclass=set:ipxe,iPXE`, pass-1 `tag:!ipxe`, pass-2 script name, same L2 subnet, UDP 67/69/4011, and DNS/HTTPS to `hooxpu-api.foztor.net`.
- **No DHCP/boot entry:** match `dhcp-range=<subnet>,proxy` to your LAN and ensure the rig sends client-arch 7/9 (UEFI) or 0 (BIOS).
