# s5e8835 / Galaxy Tab S9 FE (SM-X610) mainline bring-up notes

## Scope and status

Goal: minimal mainline Linux 7.3.9 bring-up for SM-X610 (`s5e8835`) with a framebuffer console only. No UART/earlycon, no real display controller driver, no boot image creation, and no hardware boot testing were performed.

The work tree is built in-tree at:

`/home/lapchong/arm_mpu/s9fe_exynos/SAMFW.COM_SM-X610_XSP_X610XXS8CYG1_fac/linux7/linux-7.3.9`

Unchanged reference/vendor trees are one level above:

- `s5e8835/` — vendor kernel DTS sources
- `s5e8835_fb_bars/` — framebuffer/DECON reference program
- `u-boot/` — custom Exynos mobile U-Boot sources
- `linux7/linux-7.3.9/` — mainline kernel being modified

No ramoops/PSTORE support was added for this first bring-up. The user explicitly chose to drop ramoops initially.

## Source-derived hardware facts

### SoC and CPU

Sources: `s5e8835/arch/arm64/boot/dts/exynos/s5e8835.dts` CPU nodes around lines 5370–5500 and PSCI node at lines 5527–5529.

- 8 CPUs, PSCI enable method.
- Vendor CPU reg values: `0x0`, `0x100`, `0x200`, `0x300`, `0x400`, `0x500`, `0x600`, `0x700`.
- First four CPU nodes use vendor internal `"arm,ananke"` naming; upper four use `"arm,hercules"`. The mainline DTS maps these to `"arm,cortex-a55"` and `"arm,cortex-a78"` respectively.
- Vendor PSCI: `compatible = "arm,psci-1.0"`, `method = "smc"`.
- Vendor idle-states (`ananke-cpu-sleep`, `hercules-cpu-sleep`, suspend parameter `0x10000`) were omitted for initial bring-up.
- CPU MPIDR/reg values and PSCI behavior are source-derived only and are not hardware-verified.

### GIC

Source: vendor `s5e8835.dts` lines 9920–9928.

- Compatible: `arm,gic-400` (GICv2).
- Vendor node is named `interrupt-controller@12b00000`; the first register address is `0x12b01000`.
- Four reg entries, preserving vendor ranges exactly:
  - `0x12b01000`, size `0x1000` (GICD)
  - `0x12b02000`, size `0x1000` (GICC)
  - `0x12b04000`, size `0x2000` (GICH)
  - `0x12b06000`, size `0x2000` (GICV)
- Vendor maintenance interrupt: PPI 9 with flags `0xf04`, i.e. `GIC_CPU_MASK_SIMPLE(4) | IRQ_TYPE_LEVEL_HIGH`.
- Mainline node keeps `#interrupt-cells = <3>`, `#address-cells = <0>`, `#size-cells = <1>`, and is named `interrupt-controller@12b01000` to match its first reg address.
- The vendored GICC size `0x1000` is preserved. Mainline examples sometimes use `0x2000`; this discrepancy remains a potential runtime/schema check item.
- Mainline `exynos990.dtsi` uses the same `arm,gic-400` layout with `#address-cells = <0>` / `#size-cells = <1>` and four `reg` entries.

### Timer

Source: vendor `s5e8835.dts` lines 9956–9960.

- `compatible = "arm,armv8-timer"`
- Interrupts: PPI 13, 14, 11, 10, all `IRQ_TYPE_LEVEL_LOW` (vendor flags `0x08`).
- `clock-frequency = <26000000>` (0x18cba80).
- U-Boot evidence confirms the 26 MHz rate and broken `CNTFRQ_EL0` workaround:
  - `u-boot/configs/gts9fepwifi_defconfig`: `CONFIG_COUNTER_FREQUENCY=26000000`, `CONFIG_ARMV8_CNTFRQ_BROKEN=y`
  - `u-boot/board/samsung/exynos-mobile/exynos-mobile.c` reads the timer node's `clock-frequency` because the previous bootloader may leave `CNTFRQ_EL0` unset.

### Memory layout — inferred, not explicit in vendor DTS

The vendor SoC DTS has no explicit `/memory` node. The mainline `/memory@80000000` layout is therefore an inference:

- Low bank: `0x80000000`–`0x100000000` (2 GB).
  - Supported by low `alloc-ranges` and fixed carveouts in vendor reserved-memory.
- High bank: `0x880000000`–`0xa00000000` (6 GB).
  - `cp_rmem` starts at `0x8_80000000` (`cp_rmem` at vendor line 340; values at lines 340–352).
  - Upper-bank `alloc-ranges` end at `0x9_00000000 + 0x80000000` etc., ending at `0xa_00000000` (vendor lines 390 and 399).
  - High bank start `0x8_80000000` is inferred from the high-bank carveouts (`cp_rmem`) and total 8 GB device capacity; it is not read from an explicit vendor memory node.
- Total represented memory: 2 GB + 6 GB = 8 GB.
- Root is encoded with `#address-cells = <2>`, `#size-cells = <2>`, so the combined memory node is:
  - `<0x0 0x80000000 0x0 0x80000000>` and `<0x8 0x80000000 0x1 0x80000000>`.

Do not treat the bank boundaries as hardware-validated until a real boot/logic analyzer or bootloader memory map confirms them.

### Framebuffer facts

Sources:

- `s5e8835_fb_bars/bars.c` lines 3–5: `FB_BASE = 0xfa200000`, `WIDTH = 1600`, `HEIGHT = 2560`.
- `bars.c` lines 17–20: pixels are XRGB8888 little-endian (`0x00RRGGBB`), matching mainline format name `x8r8g8b8`.
- `s5e8835/arch/arm64/boot/dts/samsung/gts9fepwifi/gts9fepwifi_eur_open_w00_r07.dts` lines 5583–5586:
  - `video-rmem` reg `<0x00 0xfa200000 0xfa0000>`.
- Calculation: `1600 * 2560 * 4 = 0xfa0000` bytes.
- The vendor board DTS registers the framebuffer as a reserved-memory region; the mainline board DTS does the same with `no-map`.

## Mainline DTS changes

### New files

- `arch/arm64/boot/dts/exynos/s5e8835.dtsi`
- `arch/arm64/boot/dts/exynos/s5e8835-gts9fe.dts`

### Modified file

- `arch/arm64/boot/dts/exynos/Makefile`: added `s5e8835-gts9fe.dtb` to the `dtb-$(CONFIG_ARCH_EXYNOS)` list.

### Chosen/graphics node

The board DTS declares:

```dts
chosen {
    #address-cells = <2>;
    #size-cells = <2>;
    ranges;

    bootargs = "console=tty0 loglevel=8 panic=0 clk_ignore_unused pd_ignore_unused maxcpus=1";

    framebuffer: framebuffer {
        compatible = "simple-framebuffer";
        memory-region = <&framebuffer_reserved>;
        width = <1600>;
        height = <2560>;
        stride = <6400>;
        format = "x8r8g8b8";
    };
};
```

Details:

- `stride = 6400 = 1600 * 4`.
- The framebuffer node deliberately omits `reg` and uses only `memory-region`. `drivers/video/fbdev/simplefb.c` warns and prefers `memory-region` when both are present; upstream `exynos2200-g0s.dts` uses the same chosen-node pattern.
- `x8r8g8b8` is used instead of the vendor U-Boot fallback's `a8r8g8b8`; the alpha byte is unused by the XRGB8888 reference code.
- The framebuffer is initially limited to one CPU with `maxcpus=1` to isolate early bring-up. Remove `maxcpus=1` only after the framebuffer console is known to work, to test all 8 CPUs.
- `clk_ignore_unused` and `pd_ignore_unused` are included because no Exynos clock/power-domain drivers are enabled in this minimal kernel.

### Reserved-memory list

All fixed carve-outs below are flattened as direct children of `/reserved-memory` in `s5e8835.dtsi` (and the framebuffer reservation is added in the board DTS). Mainline only scans direct children for reserved-memory reservation, so vendor nested nodes under `debug_snapshot` were flattened.

| Node | Address | Size | Notes |
|---|---:|---:|---|
| `ect-binary@90000000` | `0x90000000` | `0x3a000` | vendor `ect_binary` |
| `seclog-mem@c3000000` | `0xc3000000` | `0x80000` | vendor `seclog_mem` |
| `debug-kinfo@fcfff000` | `0xfcfff000` | `0x1000` | vendor fixed |
| `debug-snapshot-header@fd000000` | `0xfd000000` | `0x10000` | flattened vendor `debug_snapshot/header` |
| `log-kernel@fd010000` | `0xfd010000` | `0x200000` | flattened vendor `debug_snapshot/log_kernel` |
| `log-s2d@fd210000` | `0xfd210000` | `0x600000` | flattened vendor `debug_snapshot/log_s2d` |
| `log-arrdumpreset@fec10000` | `0xfec10000` | `0x370000` | flattened vendor `debug_snapshot/log_arrdumpreset` |
| `log-platform@8ad000000` | `0x8_ad000000` | `0x400000` | flattened vendor `debug_snapshot/log_platform` |
| `log-first@8ad400000` | `0x8_ad400000` | `0x200000` | flattened vendor `debug_snapshot/log_first` |
| `log-kevents@8ad600000` | `0x8_ad600000` | `0x500000` | flattened vendor `debug_snapshot/log_kevents` |
| `log-itmon-history@8adb10000` | `0x8_adb10000` | `0x1000` | direct vendor child |
| `wdtmsg@8adb11000` | `0x8_adb11000` | `0x1000` | direct vendor child |
| `log-itmon@fffe0000` | `0xfffe0000` | `0x20000` | vendor fixed |
| `log-bcm@fbc00000` | `0xfbc00000` | `0x400000` | vendor fixed; retained; not ramoops |
| `s2mpu-table@c1800000` | `0xc1800000` | `0x800000` | vendor fixed |
| `cp-rmem@880000000` | `0x8_80000000` | `0x10000000` | vendor fixed |
| `cp-rmem1@890000000` | `0x8_90000000` | `0x12100000` | vendor fixed |
| `gnss-rmem@ee000000` | `0xee000000` | `0x600000` | vendor fixed |
| `teegris-rmem@ed310000` | `0xed310000` | `0x2000` | vendor fixed |
| `sec-rdx-bootdev@8b0000000` | `0x8_b0000000` | `0x7e00000` | vendor fixed |
| `mfc-fw-rmem@8a3000000` | `0x8_a3000000` | `0x400000` | vendor fixed (vendor had reusable shared-dma-pool) |
| `secure-camera@96000000` | `0x96000000` | `0x4000000` | vendor fixed (vendor had reusable shared-dma-pool) |
| `framebuffer@fa200000` | `0xfa200000` | `0xfa0000` | board DTS; vendor `video-rmem` |

All mainline entries use `no-map` to protect these ranges from the Linux page allocator. This is intentionally simpler than preserving vendor `reusable`/DMA-pool semantics, because this minimal kernel has no drivers requesting them.

Reserved-memory validation script check result:

- 23 regions total (22 in SoC DTSI + framebuffer in board DTS).
- Every region lies inside one of the two inferred memory banks.
- No pairwise overlaps among any of the 23 regions.
- Low-bank covered range: `0x90000000`–`0x100000000`.
- High-bank covered range: `0x8_80000000`–`0x8_b7e00000`.

### Omitted dynamic vendor reservations

The vendor `/reserved-memory` also has dynamic `size`/`alloc-ranges` nodes with no fixed `reg`; these were omitted because mainline has no drivers that would consume them and they would otherwise reserve arbitrary memory from usable RAM:

- `log_backtrace`, `memlog_region`
- `abox-dbg`, `abox-slog`, `abox-rmem`, `abox-rdma-compr`
- `wifibt_if`, `icpu_fw_rmem`
- `contexthub_rmem`, `npu-fw-rmem`
- `crypto`, `vstream`, `tui`, `rbin`, `vframe`, `vscaler`, `gpu_buffer`

Vendor `log_kevents_small` was also omitted because its vendor node has `status = "no"`.

Residual risk: workloads or firmware drivers expecting these vendor dynamic reservations are unsupported in this bring-up; any bootloader/firmware that still relies on the physical placement of secure/module regions is outside this minimal kernel's control.

### Ramoops decision

- Ramoops/PSTORE is intentionally omitted for initial bring-up.
- `0xfbc00000` overlaps vendor `log_bcm`; the candidate ramoops placement was rejected because it would collide with that carve-out.
- `log_bcm` remains reserved no-map.
- No `CONFIG_PSTORE*` configuration was enabled.

## Config and initramfs

### Config fragment

- File: `arch/arm64/configs/s5e8835-gts9fe.config`
- Generated in-tree `.config` using:
  ```sh
  make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- allnoconfig
  scripts/kconfig/merge_config.sh -m .config arch/arm64/configs/s5e8835-gts9fe.config
  make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- olddefconfig
  ```
- Important: run `allnoconfig`/`olddefconfig` with `CROSS_COMPILE=aarch64-linux-gnu-`. Running Kconfig without the cross compiler can leave toolchain-dependent symbols unresolved and cause interactive prompts during the build.

Final `.config` key values verified:

- `CONFIG_ARM64=y`
- `CONFIG_ARCH_EXYNOS=y`
- `CONFIG_ARM64_4K_PAGES=y`
- `CONFIG_ARM64_VA_BITS_48=y`
- `CONFIG_ARM64_PA_BITS_48=y`
- `CONFIG_SMP=y`, `CONFIG_NR_CPUS=8`
- `CONFIG_OF=y`, `CONFIG_OF_EARLY_FLATTREE=y`
- `CONFIG_ARM_GIC=y`, `CONFIG_ARM_ARCH_TIMER=y`, `CONFIG_ARM_PSCI_FW=y`
- `CONFIG_FB=y`, `CONFIG_FB_SIMPLE=y`, `CONFIG_FRAMEBUFFER_CONSOLE=y`
- `CONFIG_VT=y`, `CONFIG_VT_CONSOLE=y`, `CONFIG_TTY=y`, `CONFIG_PRINTK=y`
- `CONFIG_DEVTMPFS=y`
- `CONFIG_BLK_DEV_INITRD=y`, `CONFIG_INITRAMFS_SOURCE="initramfs/initramfs.list"`, `CONFIG_INITRAMFS_COMPRESSION_NONE=y`
- `CONFIG_BINFMT_ELF=y`
- Initrd decompressors (`CONFIG_RD_GZIP`, `BZIP2`, `LZMA`, `XZ`, `LZO`, `LZ4`, `ZSTD`) are disabled.
- `CONFIG_CMDLINE=""` (empty; no built-in default command line).
- `CONFIG_RANDOMIZE_BASE` is not set; `CONFIG_RELOCATABLE=y`.
- `CONFIG_PSTORE*` is absent.
- `CONFIG_ARM_GIC_V3=y` is selected by arm64/Exynos Kconfig; no GICv3 DT node exists, while GICv2 (`arm,gic-400`) is described.

### Initramfs

- Source: `initramfs/init.c`
- Staging list: `initramfs/initramfs.list`
- Static no-libc AArch64 binary: `initramfs/init`
- Built with:
  ```sh
  aarch64-linux-gnu-gcc -static -nostdlib -ffreestanding \
    -fno-stack-protector -fno-builtin -O2 -Wall -Wextra \
    -no-pie -Wl,-e,_start -Wl,--build-id=none \
    -o initramfs/init initramfs/init.c
  ```
- Build this binary before the kernel build; the list file references `initramfs/init` relative to the kernel root, so build in-tree (or adjust paths for out-of-tree builds).
- The init writes `MAINLINE s5e8835 GTS9FE init starting` to `/dev/console`, then emits an `alive N` counter once per second via raw `openat`, `write`, and `nanosleep` syscalls.
- Initramfs archive contents verified:
  - `/dev` directory
  - `/dev/console` char device (5,1), mode 0600
  - `/init` static ELF, mode 0755
- `arch/arm64/boot/Image` and `vmlinux` both contain the init banner string; `usr/initramfs_data.cpio` is the generated 3072-byte uncompressed cpio archive.

## Build and validation

### Toolchain

- `aarch64-linux-gnu-gcc` 15.2.1
- `aarch64-linux-gnu-ld`
- host `make`, 12 build jobs
- smoke build command:
  ```sh
  make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j12 Image dtbs
  ```

The build completed with exit status 0. The only build warning observed was the expected `arch/arm64/Makefile: Detected assembler with broken .inst` note from the host/toolchain check; no error was produced.

### Outputs

| Artifact | Size | SHA-256 |
|---|---:|---|
| `arch/arm64/boot/Image` | 6,262,792 bytes | `ab55d56d058e60df6510903f195d413d3d85de7c5714ca05551e275f87b30bf7` |
| `arch/arm64/boot/dts/exynos/s5e8835-gts9fe.dtb` | 4,220 bytes | `ed901bd96cc16f7c64f637ebfe980acdaf8f52715a6563db86eeb7e510d95880` |
| `initramfs/init` | 2,120 bytes | `55f63d80e96a9b83c001fc3fbd71ef08b0d23c95771b46b9e52400477f32acb5` |

Checks performed:

- `file`: `arch/arm64/boot/Image` is a little-endian ARM64 kernel Image; `initramfs/init` is a static AArch64 ELF64 executable; DTB is a valid version-17 FDT of 4220 bytes.
- `scripts/dtc/dtc -I dtb -O dts` decompilation confirmed:
  - root `#address-cells = <2>`, `#size-cells = <2>`
  - board model/compatible `samsung,gts9fepwifi`, `samsung,s5e8835`
  - memory node with both 2 GB and 6 GB banks
  - GIC and timer register/interrupt values
  - all flattened reserved-memory nodes with `no-map`
  - chosen bootargs and framebuffer properties.
- `nm -u initramfs/init` reports no undefined symbols.
- Reservation overlap/bounds check passed (see above).
- No boot.img was built and no kernel was booted on hardware.

## Boot/FDT assumptions and remaining risks

1. **FDT precedence:** `/chosen/bootargs` in this DTS is only effective if this DTB is the FDT actually passed to Linux. The current custom U-Boot `board_fdt_blob_setup()` in `u-boot/board/samsung/exynos-mobile/exynos-mobile.c` copies the previous bootloader FDT from `get_prev_bl_fdt_addr()` when `CONFIG_GTS9FEPWIFI` is enabled, adds its own framebuffer node, and does not automatically use a separately supplied DTB. If the boot flow keeps using that stock FDT, these DTS bootargs and board nodes do not take effect. Verify/replace the FDT path before relying on this DTB in hardware.
2. **S-Boot framebuffer node conflict:** The same U-Boot code adds `/chosen/framebuffer@fa200000` with a `reg` property and `format = "a8r8g8b8"`, plus `/chosen/framebuffer-console`. It looks up that unit-addressed node. If S-Boot modifies the FDT that contains this DTS's `chosen/framebuffer` node, Linux could see two simplefb candidates or a different framebuffer description. Confirm the actual final FDT before boot.
3. **No real display driver:** simplefb only exposes memory; it does not configure DECON, clocks, PMIC/regulators, or panel. `s5e8835_fb_bars/bars.c` shows DECON command-mode refresh handling, but this kernel does not implement it. A blank screen may occur even when the kernel boots if the bootloader left DECON unconfigured/command-mode masked.
4. **Timer/PSCI/CPU IDs:** timer frequency and PPI wiring are copied from vendor DTS; CPU reg IDs and PSCI SMC interface are source-derived. Exynos firmware quirks are not verified.
5. **GIC CPU interface size:** vendored GICC size is `0x1000`, while some mainline GIC-400 DTs use `0x2000`; preserved vendor value. If GIC driver probe fails, inspect this first.
6. **Memory banks:** layout is inferred. If the actual bootloader memory map differs, adjust `/memory@80000000` and reserved-memory checks before enabling more drivers.
7. **UART/console:** no serial or earlycon node is included; early diagnostics before simplefb registration are limited to whatever the bootloader displays. `loglevel=8` is set to maximize console output once fb console is available.
8. **Dynamic vendor reservations omitted:** no vendor remoteproc/secure/DMA-heap support exists in this kernel. Any firmware relying on those omitted dynamic regions will not get them reserved or initialized by Linux.
9. **No hardware validation:** all results above are static/build-time checks only.
