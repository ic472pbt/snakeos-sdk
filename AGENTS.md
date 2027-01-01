# AGENTS.md

Embedded Linux SDK (Cavium/StarSemi STR8100 BSP, "Snake OS" V1.1.0 fork, ~2010) for the
STR8132 NAS board: u-boot 1.1.4 + Linux 2.6.16 + uClibc rootfs, packaged as SPI-flash
MTD firmware images. No git repo, no tests/lint/CI, no package manager.

## Toolchain — do not substitute
- Bundled cross toolchain: `tools/arm-uclibc-3.4.6` (gcc 3.4.6 / uClibc, `-march=armv4t`).
  `Rules.make` prepends its `bin/` to PATH; top `Makefile` hardcodes `CC=arm-linux-gcc`.
  Do NOT swap in a modern toolchain — the 2.6.16 kernel and 2009-era userspace only build with this gcc.
- Bundled host binaries are 32-bit i386 ELF (`gcc`, `mkfs.jffs2`, `sumtool`); a 64-bit host
  needs the 32-bit glibc runtime (`/lib/ld-linux.so.2`, e.g. libc6-i386).
- Host also needs: `upx`, `dc`, `md5sum`, `mke2fs`/`mkfs.ext2`, `readelf`, `gzip`, and `sudo`
  (the rootfs target calls `sudo tools/mkfs.jffs2` and `mount -o loop`).

## Kernel config drives the whole build
- The top `Makefile` `include`s `kernels/linux/.config` and branches at parse time on
  `CONFIG_BLK_DEV_RAM`: `y` → `bootpImage` with gzip ramdisk INITRD; not set → `zImage` +
  `output/jffs2Image` (zImage, then `rootfs.jffs2` dd'd at flash offset 2 MiB).
- Configs live in `configs/str8132_defconfig_{jffs2,ramimage}`. Copy one to
  `kernels/linux/.config` BEFORE running make (ifeq is evaluated at parse time), then
  `make -C kernels/linux oldconfig` after each copy.
- `kernels/linux` → `linux-2.6.16-gazineu`; same symlink pattern in `apps/`
  (`busybox` → `busybox-1.20.2`, etc). Edit through the short name.
- The `00X-*.patch` files at the SDK root are SVN-format diffs against `kernels/linux/...`
  (apply with `patch -p0` from SDK root); some are already applied in-tree — check before re-applying.

## Build flow & gotchas
- Bare `make` = `clean-output` first (wipes `rootfs/target/` and `output/*`) → zImage → rootfs → kernel image.
  For incremental work run individual targets in order:
  `make -C kernels/linux oldconfig && make pre-build-kernel && make root_fs && make kernel`.
  `make root_fs` also builds+installs kernel modules using the current .config.
- `slim_rootfs` strips and runs `upx -7` on a hardcoded binary list in the top Makefile;
  when adding/removing apps update that list and `apps/Makefile` `to_install` together.
- Rootfs assembly: base overlay `rootfs/default/` + `rootfs/rootfs_dev.tar.bz2` (/dev) +
  kernel modules + `make -C apps install`; then `cp_lib_to_target.sh` copies only the
  `NEEDED` shared libs found in target ELF files out of the toolchain into `rootfs/target/lib`
  (new libs won't appear unless the binary really needs them).
- `etcfs/etc` and `rootfs/default/etc` are DIFFERENT trees: runtime/factory-reset /etc
  defaults live in `etcfs/etc` and get tarred into
  `rootfs/default/usr/share/snake/default.tar.gz` by `mk_snakeos_image.sh` (it also writes
  `etcfs/etc/version`, `build`, `motd` from `CURRVER`); only a few files are baked into the
  base image under `rootfs/default/etc`.
- Size gates (mk_snakeos_image.sh aborts if exceeded): kernel ≤ 0xF0000 (960K),
  rootfs.jffs2 ≤ 0x2a0000 (`ROOTFS_SIZE` in `Rules.make`). Keep the two in sync.
- Full release: `./mk_snakeos_image.sh` from SDK root (must run at top; uses $PWD, chowns
  rootfs/default and etcfs to root and restores owner at end). It rebuilds the etc-defaults
  tarball, makes the rootfs, builds kernel twice for STR8132 (jffs2 then ramimage configs),
  then writes `snake_os/release/snakeos-V1.1.0-<date>-from-original.bin` (includes MTD0
  bootloader, binary md5 tail checksum) and `-from-snake.bin` (no bootloader). Bump `CURRVER`
  in the script for a new release version.
- `make bootloader` builds ONLY the STR8132 u-boot config (other board targets are commented
  out) → `output/u-boot.equuleus.8132.bin`.
- MTD layout: mtd0 bootloader (`snake_os/default/mtd0_bootloader.bin`, fixed) + 128K config
  + 960K kernel + 2.75M rootfs.
- Verification = the size checks above plus booting on real STR8132 hardware / tftp
  (bootpImage path); nothing here runs in a test suite.
