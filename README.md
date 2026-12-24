# w1700k-boot

Build the **Gemtek W1700K** and **XR1710G** chainloaders and recovery images with
the same boot and installation behavior. This repository publishes unofficial
W1700K builds for the UBI layout expected in OpenWrt 26.12.

## Board patches

The pinned OpenWrt revision includes [XR1710G support](https://github.com/openwrt/openwrt/pull/26296).
Its W1700K chainloader lacks the pin controller driver and skips recovery when production fails.

1. **0001 aligns W1700K boot and installation with the XR1710G.** It enables the reset
   button and LEDs, sets up UBI and the saved environment, and tries production, recovery,
   then TFTP at `192.168.1.254`. Both boards check the FIT image and use sysupgrade to
   rebuild the `factory` volume (EEPROM and MACs) from the vendor partition. This removes
   the need for a separate installer.
2. **0002 adds local recovery to both boards.** The chainloader reserves 32 MiB for
   `recovery` before sysupgrade gives the remaining space to `rootfs_data`. Holding reset
   tries that volume first, then TFTP. Write the recovery image to the volume once
   to enable local recovery.

Patch 0001 calls the factory helper before the W1700K enters the shared FIT upgrade
path. This keeps the upgrade cases and vendor data reader unchanged. The helper
checks the serial prefix against the board name. Support for relocated factory data
is separate in [PR #27056](https://github.com/openwrt/openwrt/pull/27056) and is
excluded from this build.

## Releases

| File | |
|---|---|
| `…-chainload-uboot.itb` | U-Boot, chainloaded by the vendor bootloader from `0x600000` |
| `…-initramfs-recovery.itb` | OpenWrt in RAM, with LuCI; booted from the `recovery` volume or by TFTP |

These builds support W25N04KV NAND only.
Patch 0001's message describes installation over the serial console. Patch 0002 explains
how to populate the recovery volume.

**Recovery:** power on, press reset when the status LED turns red and hold it until it turns
blue. The recovery system comes up at `192.168.1.1` (LuCI, `w1700k-rescue`) with the blue LED
blinking slowly; production volumes are left alone.

## Building

```sh
./build.sh                    # build W1700K in Docker
./build.sh --device xr1710g   # build XR1710G in Docker
./build.sh --fresh            # also update feeds and download sources
./build.sh --attach           # follow a running build
./release.sh --dry-run        # preview the W1700K release before running ./release.sh
```

- `patches/` holds just the two commits on the OpenWrt branch `w1700k-ubi-layout`.
  From the OpenWrt checkout, export them to an empty directory with
  `git format-patch -U1 <REPO_COMMIT>..w1700k-ubi-layout -o <patches-dir>`.
  One line of context keeps the serial check independent of the adjacent reads changed
  by #27056. When testing #27056 on top of this series, use `git cherry-pick` or
  `git am --3way` for its original mailbox.
- Each build resets `openwrt/` to `REPO_COMMIT` from `settings.ini`, then applies the
  two board patches.
- `config.diff` selects the device, the recovery image and LuCI; `files/` (local, not for
  upstream) gives the recovery system its blinking blue LED and a `<model>-rescue` hostname.
- Artifacts land in `openwrt/bin/targets/airoha/an7581/`. The build checks freshness,
  recovery size, U-Boot settings and the recovery identity.
  `release.sh` publishes only a clean, pushed `HEAD`, tagged with the build date and commit.
