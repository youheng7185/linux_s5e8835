# NOTES_PINCTRL.md — minimal Samsung pinctrl + volume-key support for s5e8835

Ported **from the vendor tree only** (read-only):
`SAMFW.COM_SM-X610_XSP_X610XXS8CYG1_fac/s5e8835/`

Mainline tree (modified): `linux7/linux-7.3.9/`, branch `main`.

**Status: build-only. Nothing here has been run on hardware.**

Vendor abbreviations:
- `VD`  = vendor `drivers/pinctrl/samsung/pinctrl-exynos-arm64.c`
- `VH`  = vendor `drivers/pinctrl/samsung/pinctrl-exynos.h`
- `VDT` = vendor `arch/arm64/boot/dts/exynos/s5e8835.dts` (decompiled DTB;
  phandles unresolved, shown as raw numbers / `0xffffffff`)
- `VBD` = vendor `arch/arm64/boot/dts/samsung/gts9fepwifi/gts9fepwifi_eur_open_w00_r07.dts`
  (r00 and r05 variants are identical for the keys used here)

Mainline abbreviations:
- `MD` = mainline `drivers/pinctrl/samsung/pinctrl-exynos-arm64.c`
- `MH` = mainline `drivers/pinctrl/samsung/pinctrl-exynos.h`
- `MC` = mainline `drivers/pinctrl/samsung/pinctrl-exynos.c`
- `MS` = mainline `drivers/pinctrl/samsung/pinctrl-samsung.c`
- `MSH`= mainline `drivers/pinctrl/samsung/pinctrl-samsung.h`

---

## 1. Vendor controller inventory (task 1)

`s5e8835` has **six** pinctrl controller instances in the vendor driver
(`s5e8835_pin_ctrl[]`, VD:1112-1155) and six matching DT nodes in `VDT`.

### Instance 0 — ALIVE (ported)
- DT node: `VDT:1720` `pinctrl@11850000`, compatible `samsung,s5e8835-pinctrl`
  (VDT:1721), `reg = <0x00 0x11850000 0xa30>` (VDT:1722).
- Controller-level `interrupts` (VDT:1723): 20 entries, GIC_SPI 0x00–0x13,
  all level-high (`0x04`), interrupt-parent = GIC (phandle 0x01,
  `interrupt-controller@12b00000`, `arm,gic-400`, ~VDT:9920).
- Driver table: `s5e8835_pin_alive[]` VD:1030-1043; ctrl instance VD:1113-1121
  (`.eint_gpio_init`, `.eint_wkup_init`, `.suspend`, `.resume`).
- Banks (all `exynos850_bank_type_alive`):

| bank | pins | reg offset | eint type | eint_offset | fltcon_offset | vendor line |
|------|------|-----------|-----------|-------------|---------------|-------------|
| gpa0 | 8 | 0x00 | EINTW (WKUP) | 0x00 | 0x00 | VD:1031 |
| gpa1 | 4 | 0x20 | EINTW (WKUP) | 0x04 | 0x08 | VD:1032 |
| gpq0 | 3 | 0x40 | EINTN (none) | — | — | VD:1033 |
| gpq1 | 2 | 0x60 | EINTN (none) | — | — | VD:1034 |
| gpc0 | 1 | 0x80 | EINTW (WKUP) | 0x08 | 0x0c | VD:1035 |
| gpc1 | 1 | 0xa0 | EINTW (WKUP) | 0x0c | 0x10 | VD:1036 |
| gpc2 | 1 | 0xc0 | EINTW (WKUP) | 0x10 | 0x14 | VD:1037 |
| gpc3 | 1 | 0xe0 | EINTW (WKUP) | 0x14 | 0x18 | VD:1038 |
| gpc4 | 1 | 0x100 | EINTW (WKUP) | 0x18 | 0x1c | VD:1039 |
| gpc5 | 1 | 0x120 | EINTW (WKUP) | 0x1c | 0x20 | VD:1040 |
| gpc6 | 1 | 0x140 | EINTW (WKUP) | 0x20 | 0x24 | VD:1041 |
| gpc7 | 1 | 0x160 | EINTW (WKUP) | 0x24 | 0x28 | VD:1042 |

- DT bank nodes (VDT, bare names, no `-gpio-bank` suffix):
  - `gpa0` VDT:1726 — gpio-controller, #gpio-cells=2, interrupt-controller,
    #interrupt-cells=2, interrupts GIC_SPI 0x00–0x07 level-high (VDT:1732)
  - `gpa1` VDT:1736 — same, interrupts GIC_SPI 0x08–0x0b (VDT:1742)
  - `gpq0` VDT:1746 — gpio-controller only (no interrupts)
  - `gpq1` VDT:1752 — gpio-controller only (no interrupts)
  - `gpc0`..`gpc7` VDT:1758..1828 — interrupt-controller, 1 interrupt each:
    GIC_SPI 0x0c, 0x0d, 0x0e, 0x0f, 0x10, 0x11, 0x12, 0x13 (VDT:1764..1834)
  - `wakeup-interrupt-controller` VDT:1892-1894:
    compatible `samsung,exynos7-wakeup-eint`, **no** `interrupts` property.
- Bank phandle symbol table: VDT:10294-10313 (`gpa0`..`gpc7` under
  `/pinctrl@11850000`).

### Instance 1 — CMGP (NOT ported)
- DT: `VDT:1897` `pinctrl@11430000`, `reg = <0x00 0x11430000 0xa90>` (VDT:1899),
  controller interrupts VDT:1900: 48 entries GIC_SPI 0x62–0x91 level-high.
- Driver: `s5e8835_pin_cmgp[]` VD:1046-1083 (36 banks: gpm0–gpm28 1-pin each at
  0x00..0x380 via `EXYNOS_CMGP_PIN_BANK_EINTW` with sysreg offset 0x288 and
  per-bank sysreg bit 0..28, plus gpc8–gpc14 1-pin each at 0x3a0..0x460 via
  `EXYNOS9_PIN_BANK_EINTW`). Ctrl instance VD:1122-1130.
- Not ported: mainline has no CMGP bank type / sysreg support for this SoC.

### Instance 2 — HSIUFS (NOT ported)
- DT: `VDT:2630` `pinctrl@13440000`, `reg = <0x00 0x13440000 0xa10>` (VDT:2632),
  interrupts VDT:2633: GIC_SPI 0x127 (295) level-high.
- Driver: `s5e8835_pin_hsiufs[]` VD:1086-1088: gpf3, 2 pins, reg 0x0,
  EINTG (eint_offset 0x00, fltcon 0x00). Ctrl instance VD:1131-1137.

### Instance 3 — PERI (NOT ported)
- DT: `VDT:2664` `pinctrl@10040000`, `reg = <0x00 0x10040000 0xa20>` (VDT:2666),
  interrupts VDT:2667: GIC_SPI 0x184 (388) level-high.
- Driver: `s5e8835_pin_peri[]` VD:1091-1100: gpp0 (8p, 0x00), gpp1 (8p, 0x20),
  gpp2 (6p, 0x40), gpg0 (5p, 0x60), gpg1 (3p, 0x80), gpg2 (2p, 0xa0),
  gpb0 (6p, 0xc0), gpb1 (4p, 0xe0) — all EINTG, `exynos850_bank_type_off`.
  Ctrl instance VD:1138-1143.

### Instance 4 — PERIMMC (NOT ported)
- DT: `VDT:3116` `pinctrl@100f0000`, `reg = <0x00 0x100f0000 0xa10>` (VDT:3118),
  interrupts VDT:3119: GIC_SPI 0x185 (389) level-high.
- Driver: `s5e8835_pin_perimmc[]` VD:1103-1105: gpf2, 6 pins, reg 0x0, EINTG.
  Ctrl instance VD:1144-1149.

### Instance 5 — VTS (NOT ported)
- DT: `VDT:3163` `pinctrl@11780000`, `reg = <0x00 0x11780000 0xa10>` (VDT:3165).
- Driver: `s5e8835_pin_vts[]` VD:1108-1110: gpv0, 4 pins, reg 0x0, EINTG.
  Ctrl instance VD:1150-1153 — **no EINT handlers at all**.

Vendor `s5e8835_of_data`: VD:1157-1160.

---

## 2. Driver port (task 2) — mainline changes

### `MD` — inserted after `exynos850_of_data` (before exynos8855 data)
- `s5e8835_pin_alive[]`: 12 banks, values copied verbatim from VD:1031-1042.
  Macro mapping (verified field-by-field):
  - vendor `EXYNOS9_PIN_BANK_EINTW(types, pins, reg, id, offs, fltcon_offs)`
    (VH:169-178: `eint_type = EINT_TYPE_WKUP`, `.eint_offset`, `.fltcon_offset`)
    ≡ mainline `GS101_PIN_BANK_EINTW(pins, reg, id, offs, fltcon_offs)`
    (MH:228-237: same type `exynos850_bank_type_alive`, `EINT_TYPE_WKUP`,
    `.eint_offset`, `.eint_fltcon_offset`). Only the struct-member name differs
    (`fltcon_offset` vs `eint_fltcon_offset`).
  - vendor `EXYNOS9_PIN_BANK_EINTN` (VH:149-156, `EINT_TYPE_NONE`)
    ≡ mainline `EXYNOS850_PIN_BANK_EINTN` (MH:154-161, same, hardcodes
    `exynos850_bank_type_alive`).
- `s5e8835_pin_ctrl[]`: single ALIVE instance.
  - `.eint_wkup_init = exynos_eint_wkup_init` — as vendor (VD:1118).
  - `.suspend`/`.resume` = `exynos_pinctrl_suspend`/`exynos_pinctrl_resume`
    — as vendor (VD:1119-1120); mainline per-bank callbacks at MC:881/MC:1002,
    member types `void (*)(struct samsung_pin_bank *)` (pinctrl-samsung.h:292-293).
  - **Deviation:** vendor also sets `.eint_gpio_init = exynos_eint_gpio_init`
    (VD:1117). Omitted: ALIVE has **no** `EINT_TYPE_GPIO` banks, so the callback
    would do nothing, and mainline `exynos_eint_gpio_init` (MC) requires a
    controller-level `interrupts` (`d->irq`), which we also omit (see §3).
    Mainline exynos850 ALIVE does the same (MD:908-917 has only
    `.eint_wkup_init`).
- `s5e8835_of_data` — same shape as vendor VD:1157-1160.

### `MSH` — extern added
`extern const struct samsung_pinctrl_of_match_data s5e8835_of_data;`
(inserted between `s3c64xx_of_data` and `s5pv210_of_data`, alphabetical).

### `MS` — of_match entry added
`{ .compatible = "samsung,s5e8835-pinctrl", .data = &s5e8835_of_data },`
inside the `#ifdef CONFIG_PINCTRL_EXYNOS_ARM64` block (after exynosautov920,
before tesla,fsd). Compatible string copied verbatim from VDT:1721.

### Wakeup irq-chip selection (why `exynos7-wakeup-eint` works)
`exynos_wkup_irq_ids()` (MC:677-693) maps `"samsung,exynos7-wakeup-eint"` →
`exynos7_wkup_irq_chip` (MC:622, table entry MC:684-685). The vendor ALIVE
wakeup node uses exactly this compatible (VDT:1893), so it is kept verbatim.
Note: CMGP's vendor wakeup compatible `samsung,exynos-cmgp-wakeup-eint` is
**not** in the mainline table — another reason CMGP was not ported.

`exynos_eint_wkup_init` (MC:767-869) requires a child node matching
`exynos_wkup_irq_ids` (else -ENODEV) — the `wakeup-interrupt-controller` child
satisfies this. For each `EINT_TYPE_WKUP` bank **with** an `interrupts`
property it maps per-pin IRQs (`irq_of_parse_and_map` +
`exynos_irq_eint0_15` chained handler). Because no muxed banks exist, it
returns 0 without parsing controller-level interrupts — so the omitted
controller-level `interrupts` (vendor VDT:1723) is not needed.

---

## 3. DT pinctrl node (task 3) — `arch/arm64/boot/dts/exynos/s5e8835.dtsi`

Node `pinctrl_alive: pinctrl@11850000` inserted after `timer`, before
`reserved_memory`. Address/size from vendor: `reg = <0x0 0x11850000 0x0 0xa30>`
(VDT:1722) — expanded to 4 cells because this tree's root has
`#address-cells = <2>` / `#size-cells = <2>` (vendor root uses `#size-cells=1`).

- compatible `samsung,s5e8835-pinctrl` — verbatim VDT:1721.
- `wakeup-interrupt-controller` child, compatible `samsung,exynos7-wakeup-eint`,
  no `interrupts` — verbatim VDT:1892-1894.
- Bank nodes use mainline naming convention `<bank>-gpio-bank` with labels
  (`gpa0: gpa0-gpio-bank`, etc.). `samsung_banks_node_get` (MS) accepts both
  `<bank>-gpio-bank` and bare `<bank>` node names; vendor used bare names
  (VDT:1726ff). Label names match the driver `.name` fields for phandles.
- gpio-controller / #gpio-cells=2 on every bank — verbatim VDT.
- interrupt-controller / #interrupt-cells=2 / interrupt-parent=<&gic> /
  per-pin interrupts on gpa0, gpa1, gpc0-gpc7 — verbatim VDT (see table §1).
  Interrupt numbers **not** converted to `GIC_SPI n` equivalents of the raw
  vendor hex: vendor `0x00 0x04` triple = GIC_SPI 0 level-high → written as
  `GIC_SPI 0 IRQ_TYPE_LEVEL_HIGH` etc. (0x04 = IRQ_TYPE_LEVEL_HIGH).
- gpq0/gpq1: gpio-controller only, no interrupts — verbatim VDT:1746,1752.

**Deviations from vendor DT (deliberate):**
1. Controller-level `interrupts` (VDT:1723, 20 SPIs) **omitted** — follows
   mainline exynos850.dtsi style; `platform_get_irq_optional` (MS:1279) makes
   it optional and nothing consumes it without `.eint_gpio_init`.
2. `#size-cells` expansion (3-cell → 4-cell reg) forced by this tree's root.
3. Bank node names get `-gpio-bank` suffix (mainline convention).
4. Vendor DT also contains ALIVE pin state nodes (hsi2c27-bus, hsi2c28-bus,
   spi14-bus, spi14-cs, spi14-cs-func, uart0-bus, uart15-bus — VDT ~1836-1890)
   — **not** ported (not needed for the volume key; no consumers in this tree).

**Unverified:**
- Bank register offsets (0x00/0x20/0x40/0x60/0x80..0x160), eint offsets and
  fltcon offsets are copied verbatim from the vendor driver table; they are
  **not** independently verified against any register manual.
- GIC SPI numbering: vendor gpa0 starts at SPI **0** (VDT:1732); mainline
  exynos850-pinctrl.dtsi gpa0 starts at SPI **1**. DT GIC_SPI 0 = INTID 32
  (valid), so both are plausible; the vendor value is used verbatim. The same
  SPI-0-start pattern appears in the vendor s5e8535.dts (VDT sibling file,
  line 3965ff), suggesting a vendor-wide convention rather than a one-off.
  **Not verified against hardware.**
- Vendor GIC is at 0x12b00000 (phandle 0x01); mainline s5e8835.dtsi GIC is at
  0x12b01000. Interrupt *numbers* are SPI offsets and should be
  GIC-instance-independent, but this is unverified.

---

## 4. Volume keys (task 4) — `arch/arm64/boot/dts/exynos/s5e8835-gts9fe.dts`

### What the vendor actually uses
- **KEY_VOLUMEUP (0x73)** — GPIO, on **gpa1 pin 0**:
  - `VBD:2970-2982` `gpio_keys` node: compatible `gpio-keys`,
    pinctrl-names/pinctrl-0 = <0x76>, `button@3` { label
    "gpio-keys: KEY_VOLUMEUP", `linux,code = <0x73>` (VBD:2978),
    `gpios = <0xffffffff 0x00 0x0f>` (VBD:2979 — phandle unresolved, pin 0,
    flags 0x0f), `debounce-interval = <0x0f>` (VBD:2980), `gpio-key,wakeup`
    (VBD:2981) }.
  - The `0xffffffff` phandle resolves to `gpa1` per the vendor symbol table
    (VBD:7965 lists `gpio_keys/button@3:gpios:0` among gpa1 consumers; the
    pinctrl state it references, phandle 0x76, is `key-volup` on `gpa1-0`,
    VBD:7933).
  - Pin state `key-volup`, `VBD:5551-5557` (fragment@61, VBD:5546-5565):
    `samsung,pins = "gpa1-0"`, `samsung,pin-function = <0x0f>` (= EINT),
    `samsung,pin-pud = <0x03>` (= pull-up), `samsung,pin-drv = <0x03>`.
- **KEY_VOLUMEDOWN (0x72)** — **PMIC only, no GPIO**:
  `VBD:1736-1748` `s2mpu15-keys` (S2MPU15 PMIC keys node):
  button@1 KEY_POWER 0x74 (wakeup), button@2 KEY_VOLUMEDOWN 0x72 (VBD:1744-1746).
  No gpios property → **not** addable to a gpio-keys node. Only VOLUMEUP is
  ported. (Same in r00/r05 variants.)

### What was added (board dts)
- `&pinctrl_alive { key_volup: key-volup { ... } }` — verbatim translation of
  VBD:5551-5557 using macros from `exynos-pinctrl.h`:
  `EXYNOS_PIN_FUNC_EINT` = 0xf (exynos-pinctrl.h:76), `EXYNOS_PIN_PULL_UP` = 3
  (exynos-pinctrl.h:16), `samsung,pin-drv = <3>` (raw vendor value 0x03 kept
  as a number — no mainline macro for drv).
- `gpio-keys-polled` node: compatible `gpio-keys-polled`, `poll-interval = <50>`
  (task requirement; parsed by gpio_keys_polled.c:164), button `volume-up`:
  - `gpios = <&gpa1 0 GPIO_ACTIVE_LOW>` — pin 0 from vendor; polarity
    **active-low** from vendor flags `0x0f` (bit0 = GPIO_ACTIVE_LOW; the other
    bits 2/4/8 = SINGLE_ENDED/LINE_OPEN_DRAIN/TRANSITORY are ignored by
    gpiolib). This is a direct vendor value, not a guess.
  - `linux,code = <KEY_VOLUMEUP>` (115 = 0x73, matches vendor 0x73; macro via
    `<dt-bindings/input/input.h>` → `linux-event-codes.h`).
  - `debounce-interval = <15>` (vendor 0x0f = 15).
  - `gpio-key,wakeup` **omitted**: gpio_keys_polled.c:188 reads it and
    :282-285 rejects wakeup buttons with -EINVAL ("does not support wakeup").
  - `pinctrl-names`/`pinctrl-0 = <&key_volup>` kept **for documentation
    only**: neither gpio_keys.c nor gpio_keys_polled.c contains any pinctrl
    handling (grep 'pinctrl' in both drivers: empty). The vendor node had
    pinctrl-0 (VBD:2973-2974) but the driver never applied it; the mainline
    driver does not either. **The pin configuration therefore depends on the
    bootloader / hardware reset state, not on this DT** — see caveats.

**Unverified:**
- Key polarity: derived from vendor gpios flags 0x0f (active-low bit set) and
  consistent with pull-up + button-to-GND wiring, but the physical wiring is
  not in the vendor tree; **not verified on hardware**.
- `samsung,pin-drv = <3>`: raw vendor value, meaning of drv encoding unknown
  (not decoded from any vendor doc in the tree).
- Whether the bootloader (which "handles cmdline" per recent commits) already
  configures gpa1-0 as EINT input with pull-up. If not, and nothing else
  configures the pin, the polled key may read garbage or nothing — the DT
  pinctrl state above is **not applied by any driver in this tree**.

---

## 5. Config (task 5) — `arch/arm64/configs/s5e8835-gts9fe.config`

Appended:
```
CONFIG_PINCTRL_SAMSUNG=y
CONFIG_PINCTRL_EXYNOS=y
CONFIG_PINCTRL_EXYNOS_ARM64=y
CONFIG_GPIOLIB=y
CONFIG_INPUT=y
CONFIG_INPUT_KEYBOARD=y
CONFIG_KEYBOARD_GPIO_POLLED=y
CONFIG_INPUT_EVDEV=y
CONFIG_DEBUG_FS=y
```
- The five requested: PINCTRL_SAMSUNG, GPIOLIB, KEYBOARD_GPIO_POLLED,
  INPUT_EVDEV, DEBUG_FS.
- Added beyond the request (required for the build/feature to exist):
  - `CONFIG_PINCTRL_EXYNOS` + `CONFIG_PINCTRL_EXYNOS_ARM64` — compile/link
    `pinctrl-exynos-arm64.c` (Makefile:7); already =y in the working .config.
  - `CONFIG_INPUT` — prerequisite of INPUT_KEYBOARD/INPUT_EVDEV.
  - `CONFIG_INPUT_KEYBOARD` — Kconfig dependency of KEYBOARD_GPIO_POLLED.
- DEBUG_FS gives `/sys/kernel/debug/gpio` (gpio chip debug dump) — note the
  existing .config comment "GUP_TEST needs to have DEBUG_FS enabled".
- Pre-existing .config already had PINCTRL_SAMSUNG/GPIOLIB =y; the fragment
  was re-merged and `make olddefconfig` run before building.

---

## 6. Build (task: "Build only. Do not claim it works.")

- Config: `scripts/kconfig/merge_config.sh -m .config
  arch/arm64/configs/s5e8835-gts9fe.config` + `make olddefconfig`.
  Note: the fragment redefines `CONFIG_INITRAMFS_SOURCE` from the previous
  absolute path (`out/stages/stage-manual/initramfs/initramfs.list`) to the
  in-tree relative path `initramfs/initramfs.list`; that file exists in the
  tree, so the build is consistent.
- Build: `make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j$(nproc) Image dtbs`
  (per `build.sh`).
- Build note: dtc 1.7.2 rejects a top-level node placed *after* the root
  `/ { ... };` block ("syntax error"), so `gpio-keys-polled` was moved inside
  the root block of the board dts (kernel convention; all other exynos board
  dts files do the same).
- DTB verified by decompiling the output (`dtc -I dtb -O dts`):
  `pinctrl@11850000` + 12 banks, `key-volup` = gpa1-0 / func 0x0f / pud 0x03 /
  drv 0x03, `gpio-keys-polled` poll-interval 50, volume-up gpios
  `<gpa1 0 GPIO_ACTIVE_LOW>`, linux,code 0x73, debounce 15 — all as intended.
- Result: **build succeeded** (exit 0) — `arch/arm64/boot/Image` and
  `arch/arm64/boot/dts/exynos/s5e8835-gts9fe.dtb` produced;
  `pinctrl-exynos-arm64.o` and `gpio_keys_polled.o` compiled in; the
  compatible strings `samsung,s5e8835-pinctrl` and `gpio-keys-polled` are
  present in the Image. **No hardware test performed.**

---

## 7. Summary of unverified items (do not guess — flagged, not resolved)

1. All bank register/eint/fltcon offsets: verbatim from vendor driver, no
   second source.
2. GIC SPI numbering start (vendor 0 vs mainline exynos850 1) — unverified.
3. GIC base mismatch vendor 0x12b00000 vs mainline 0x12b01000 — interrupt
   numbers assumed instance-independent; unverified.
4. Volume-up polarity (active-low) — from vendor flags bit0; wiring unverified.
5. `samsung,pin-drv = <3>` semantics — raw vendor value, undecoded.
6. Whether anything (bootloader, hardware default) configures gpa1-0 as
   EINT/pull-up at boot — the DT pinctrl state is inert in this tree.
7. gpio-keys-polled wakeup rejection means volume-up cannot wake the system
   with this driver (vendor used interrupt-driven gpio-keys + wakeup).