# Snake OS SDK — STR8132 NAS board

Embedded Linux SDK for the STR8132 NAS board (Cavium/StarSemi STR8100 BSP):
u-boot 1.1.4 + Linux 2.6.16 + uClibc userspace, packaged as SPI-flash MTD
firmware images. This is the "Snake OS" V1.1.0 vendor fork, circa 2010,
checked in as-is with build outputs excluded.

The original 2010 release images are kept under
`snake_os/release/snakeos-V1.1.0-20100418-from-{original,snake}.zip` as the
reference for what a built firmware looks like.

## Layout

| path | what |
| --- | --- |
| `boot/u-boot-1.1.4` | bootloader source (STR8132 config only) |
| `kernels/linux` → `linux-2.6.16-gazineu` | kernel source (edit through the symlink) |
| `apps/*` | ~20 prebuilt/pre-packaged userspace apps (busybox 1.20.2, dropbear DROPBEAR_2026.95, opkg, ...) |
| `rootfs/default` | base rootfs overlay; `rootfs/target` is assembled by the build |
| `etcfs/etc` | runtime / factory-reset /etc defaults (a *different* tree from `rootfs/default/etc`) |
| `configs` | `str8132_defconfig_{jffs2,ramimage}` kernel configs |
| `tools/arm-uclibc-3.4.6` | bundled cross toolchain (gcc 3.4.6 / uClibc, `-march=armv4t`) |
| `snake_os/release` | release images (generated; the 2010 vendor zips are kept) |
| `00X-*.patch` | SVN-format kernel diffs, apply with `patch -p0` from the SDK root (some are already applied in-tree — check first) |

## Building

Requirements — a 32-bit host: the bundled host binaries (`gcc`, `mkfs.jffs2`,
`sumtool`) are i386 ELF, so a 64-bit distro needs the 32-bit glibc runtime
(`libc6-i386`), plus `upx`, `dc`, `md5sum`, `mke2fs`, `readelf`, `gzip`, `sudo`.
Do **not** substitute a modern cross toolchain: the 2.6.16 kernel and
2009-era userspace only build with the bundled gcc 3.4.6.

1. Pick a config and copy it to `kernels/linux/.config` **before** running
   make (the top Makefile branches on `CONFIG_BLK_DEV_RAM` at parse time),
   then `make -C kernels/linux oldconfig`:
   - `configs/str8132_defconfig_jffs2` → `zImage` + jffs2 rootfs at flash offset 2 MiB
   - `configs/str8132_defconfig_ramimage` → `bootpImage` with gzip ramdisk INITRD (tftp boot)
2. `make` — wipes `output/` and `rootfs/target/`, then builds zImage, rootfs,
   kernel image. Incremental:
   `make -C kernels/linux oldconfig && make pre-build-kernel && make root_fs && make kernel`.
3. Full release: `./mk_snakeos_image.sh` from the SDK root. Builds both kernel
   configs, enforces size gates (kernel ≤ 960 K, rootfs ≤ 2.75 M), and writes
   `snake_os/release/snakeos-V1.1.0-<date>-from-original.bin` (with MTD0
   bootloader) and `-from-snake.bin` (without). Bump `CURRVER` in the script
   for a new version.

Flash layout: mtd0 bootloader (`snake_os/default/mtd0_bootloader.bin`, fixed)
+ 128 K config + 960 K kernel + 2.75 M rootfs.

There are no tests or CI; verification is the size gates plus booting on real
STR8132 hardware or over tftp. `AGENTS.md` in this repo documents the build
flow and its gotchas in more detail.

## 64 MB RAM upgrade

**Hardware required.** This tree is configured for **64 MB** RAM
(`CONFIG_STR8100_DRAM_64M=y` in both `configs/str8132_defconfig_*`, and
`RAM_SIZE` = `RAM_SIZE_512MBIT` → `PHYS_SDRAM_1_SIZE = 0x04000000` in
`boot/u-boot-1.1.4/include/configs/star_equuleus_8132.h`). The board must
have a 64 MB SDRAM chip soldered in — **HY5DU121622CTP-D43 or similar**.
64M-configured firmware on a 32 MB board will not run correctly (u-boot
DRAM init and memtest run past the real memory), so do the chip swap first,
then flash. Conversely a 32M kernel on a 64M board works but wastes half
the RAM.

### Boot block (u-boot / MTD0)

    make bootloader    # -> output/u-boot.equuleus.8132.bin

Built from `boot/u-boot-1.1.4` via the `star_equuleus_8132_config` target;
the RAM size comes from the header above. Flash it to the boot block
(MTD0, 256 K at flash offset 0): load over tftp from the u-boot serial
prompt and erase/write mtd0, or reprogram the SPI flash directly.

Caveat: `mk_snakeos_image.sh` does **not** rebuild u-boot (its
`#make bootloader` line is commented out) — the `-from-original.bin` image
embeds the fixed `snake_os/default/mtd0_bootloader.bin` (256 K, 2009,
32M-era build). To carry the 64M boot block in release images, replace
that file with the fresh build padded to 256 K:

    dd if=/dev/zero of=snake_os/default/mtd0_bootloader.bin bs=256K count=1
    dd if=output/u-boot.equuleus.8132.bin of=snake_os/default/mtd0_bootloader.bin conv=notrunc

The `-from-snake.bin` update image excludes MTD0 by design, so the boot
block must be updated separately from config/kernel/rootfs.

### Kernel

    cp configs/str8132_defconfig_jffs2 kernels/linux/.config
    make -C kernels/linux oldconfig
    make kernel        # -> output/zImage.8132 (+ rootfs.jffs2 at 2 MiB)

Use `configs/str8132_defconfig_ramimage` for the tftp-booted `bootpImage`
variant instead. `CONFIG_STR8100_DRAM_64M` is what tells the kernel about
the larger memory — u-boot and kernel must agree, so flash both together.
