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
| `apps/*` | ~20 prebuilt/pre-packaged userspace apps (busybox 1.14.2, dropbear 0.52, samba 2.0.10, ...) |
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
