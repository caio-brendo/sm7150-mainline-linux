# Mi 9T davinci — touchscreen GT9886

## Purpose and status

This document records the working Linux configuration and validation evidence for Xiaomi Mi 9T (`davinci`, Qualcomm SM7150), so maintenance can continue without chat history. The validated combination is the Samsung panel, Goodix GT9886 and kernel `7.1.0-touchtest`. The Visionox path is unvalidated: the compatible-only Visionox test boot made the physical display black.

The driver patch here is the tested patch, including known upstream risks. Do not assume its wake sequence is safe for every chip supported by `goodix_gtx8`.

## Hardware and software profile

- Device: Xiaomi Mi 9T / Redmi K20, `davinci`, SM7150; board compatible `xiaomi,davinci-samsung`.
- Tested panel: `samsung,ams639rq08`. Alternative source panel: `visionox,g1639fp106`; not validated on this replacement display.
- Touch: Goodix GT9886, Normandy, I²C-7 (`i2c@a84000`), address `0x5d`, compatible `goodix,gt9886`.
- Observed version data: `sensor_id = 1`, VID bytes `03 04 02 23`. Initial 12-byte version response: `4f 52 5f 47 31 00 00 0a 39 38 38 36` (`OR_G1...9886`); PID starts at offset 8.
- Base: `sm7150-mainline/linux`, commit `fd78d17954a86ea6ceb0c535e618ea129e09f8dd`; kernel release `7.1.0-touchtest`, GCC 11.4.0.
- Reference config: `CONFIG_DRM=y`, `CONFIG_DRM_PANEL=y`, `CONFIG_TOUCHSCREEN_GOODIX_GTX8=y`. Copy stored as `config-7.1.0-touchtest` beside this document.

## Pins and regulators

| Resource | DTS mapping | Validated role / caution |
|---|---|---|
| TLMM GPIO 5 | `avdd-gpios = <&tlmm 5 GPIO_ACTIVE_HIGH>` | AVDD enable. Driver requests this descriptor optionally and asserts it during power-on. |
| TLMM GPIO 6/7 | I²C-7, function `qup11` | SDA/SCL; bus is 400 kHz in the tested Samsung DTS. The source `qup-i2c7-default-state` only names pins/function; it does **not** set 16 mA or pull-up. |
| TLMM GPIO 8 | `reset-gpios = <&tlmm 8 GPIO_ACTIVE_LOW>` | Touch reset. Active pinctrl: GPIO function, 16 mA, pull-up. Logical reset asserted is active-low. |
| TLMM GPIO 9 | `interrupts-extended = <&tlmm 9 IRQ_TYPE_LEVEL_LOW>` | Touch IRQ, level-low. Active pinctrl: GPIO function, 16 mA, pull-up. Linux threaded IRQ uses `IRQF_ONESHOT`; TWRP observations used an edge trigger. |
| PM6150L `ldo6` | `vreg_l6c_3p0`, 3000–3100 mV | Touch `avdd-supply`. Also referenced as SDC2 `vqmmc`; do not toggle independently. |
| PM6150 `ldo13` | `vreg_l13a_1p8`, 1696–1904 mV | Shared panel/touch `vddio-supply`; nominal 1.8 V. |
| PM6150 `ldo18` | `vreg_l18a_2p8`, fixed 3000 mV here | Panel `vdd3p3-supply`. |
| IBB / LAB | Panel `vsn-supply` / `vsp-supply` | Panel bias rails, not Goodix supplies. |
| Other `ldo6` | PM6150 `vreg_l6a_1p2`, 1096–1304 mV | Separate node under `regulators-0`; do not confuse it with touch AVDD at PM6150L `regulators-1/ldo6`. Identify rails by symbolic name and full DT path. |

The panel and touch share ldo13. With the tested follower association, touch power follows panel prepare/unprepare.

## Root causes and validated behavior

### 1. DTS power and bus configuration

The original mainline Goodix node had `avdd-supply` but lacked the davinci AVDD-enable GPIO and shared `vddio-supply`. The tested Samsung DTS adds optional GPIO 5, maps touch VDDIO to panel ldo13, sets I²C-7 to 400 kHz, and adds active 16 mA/pull-up states for reset GPIO 8 and IRQ GPIO 9. Clock/pinctrl changes alone did not fix the shifted version stream; they are part of the tested electrical setup, not the wake fix alone.

### 2. HID-I²C wake and shifted PID

After enabling rails, the driver waits 300 ms, releases reset, waits 100 ms and confirms the controller. The wake helper then:

1. Reads one byte at `0x8040`.
2. Writes `aa 00 56` at `0x8040` to close HID-I²C mode; waits 110 ms.
3. Writes `aa` at `0x30f0`; waits 1–1.1 ms.
4. Reads `0x3100`; the successful test reported `0xbb`.
5. Re-reads version at `0x4535`.

The initial response starts `OR_G1...` and contains ASCII `9886` at offset 8, so a direct PID comparison returns `-EINVAL`. The patch retries version after wake, then has a GT9886-only fallback that searches the initial version buffer for literal `9886`. This fallback needs refinement before upstreaming.

### 3. Touch power follows display state

Panel modesets and screen-off control ldo13/ldo18. The original Goodix node had no panel association. The tested DTB adds `panel = <&panel>`; the driver registers `drm_panel_follower` only if `drm_is_panel_follower()` is true. Unprepare disables IRQ and powers down; prepare powers up, wakes the chip and enables IRQ with tracked state to balance operations.

## Pitfalls and false positives

- Temporary IRQ instrumentation read 16 bytes instead of the driver's 12-byte event header. That shifted following finger data by four bytes and caused apparent two/three-finger checksum errors. Restoring the 12-byte read removed them. Do not reintroduce the 16-byte debug read.
- A manual write of `00` to `0x4100` returned `ENXIO` (errno 6) and left the controller unresponsive until driver `unbind`/`bind`. Avoid writes to event/status registers.
- Userspace I²C reads while the Goodix driver is active contend with its event reads and can produce false checksum symptoms. Do not poll `/dev/i2c-7` during normal touch validation.
- Mainline uses level-low IRQ configuration with `IRQF_ONESHOT`; TWRP observations showed edge trigger. Treat the difference as a clue, not proof of a sensor failure.
- 400 kHz and pinctrl alone did not change the initial `OR_G...9886` stream; wake and panel power lifecycle were also required.

## Final validation evidence

| State | DSI/backlight | Goodix IRQ count | ldo6 / ldo13 | Consumers `7-005d-avdd` / `7-005d-vddio` | Checksum errors |
|---|---|---:|---|---|---:|
| Screen on before off | `enabled` / `0` | 1987 | 1 / 2 | 1 / 1 | 0 |
| Screen off | `disabled` / `4` | 2555 | 0 / 0 | 0 / 0 | 0 |
| Screen on again | `enabled` / `0` | 3638 | 1 / 2 | 1 / 1 | 0 |

Touch worked after boot and after screen-off/on. IRQ advanced during both tests; final checksum count was zero. These are recorded device observations, not a new hardware run during documentation work.

## Upstream review checklist

- Ongoing-use issue, not yet diagnosed: after screen-off/screen-on, the display sometimes returns white or gray with partial touch. A leading hypothesis is synchronous `msleep` plus I2C work in the `.prepared` panel-follower callback. Collect `dmesg` and `evtest` data before changing the design; consider moving the wake/power sequence to a workqueue only after checking callback ordering, locking and cancellation.
- Restrict `goodix_gtx8_wake()` to an explicit GT9886/Normandy quirk or compatible flag. It is currently unconditional and the driver also supports GT9896, creating regression risk.
- Decide whether to skip wake when the initial PID is already valid. A wake error currently fails `read_version()` even when the first PID matched.
- Replace the literal fallback search with the expected PID from chip data and validate the documented layout/offset instead of scanning every byte.
- Test Visionox with its actual replacement panel and matching DT before claiming support. The compatible-only Visionox test boot made the screen black; keep the functional power-following change in the Samsung DTS for now.
- TWRP dump `vtouch-supply` phandle `0x3ef` remains unresolved. Live ldo13 was validated and is the source panel VDDIO; do not claim the TWRP phandle identity is proven.
- GPIO 8/9 have the tested 16 mA/pull-up pinctrl state. GPIO 6/7 remain QUP `qup11` without explicit drive/bias properties in this DTS.
- Review panel-follower API and shared-regulator effects before upstreaming; validation covers one davinci GT9886/Samsung setup.

## Build, deploy and diagnose runbook

### Build on Linux VM

Never check out a Linux kernel on Windows/NTFS. Use the VM clone and output directory:

```sh
cd /home/ubuntu/mi9t-mainline-linux-git
make O=/home/ubuntu/mi9t-touch-kernel-out ARCH=arm64 -j3 Image dtbs
# Or only the davinci Samsung DTB:
make O=/home/ubuntu/mi9t-touch-kernel-out ARCH=arm64 \
  qcom/sm7150-xiaomi-davinci-samsung.dtb
```

Keep release and modules matched. This kernel is `7.1.0-touchtest`; do not mix modules from `7.1.0-sm7150fix`. Goodix is built-in (`=y`).

### Safe ESP layout

- Test entry: `/boot/efi/loader/entries/touch-kernel-test.conf` → `/vmlinuz-touch-test` and `/dtbs/qcom/sm7150-xiaomi-davinci-touch-panel-test.dtb`.
- Fallback: `/boot/efi/loader/entries/ubuntu.conf` → `/vmlinuz-fix` and original `sm7150-xiaomi-davinci-battery-final.dtb`.
- Preserve fallback kernel, DTB and entry. Verify hashes and entry paths before selecting a test default. Keep a known-good rollback path before reboot.

### Post-boot diagnostics

```sh
uname -r
sudo dmesg | grep -iE 'goodix|7-005d|8040|30f0|3100|4535|avdd'
grep -i goodix /proc/interrupts
sudo grep -E 'gpio[5-9] ' /sys/kernel/debug/gpio
sudo grep -E 'ldo6|ldo13|ldo18|7-005d' /sys/kernel/debug/regulator/regulator_summary
grep . /sys/class/drm/card0-DSI-1/{status,enabled}
grep . /sys/class/backlight/ae94000.dsi.0/{brightness,bl_power}
```

Validate touch without parallel I²C polling: record IRQ count, touch the screen and compare IRQ/checksum logs. For screen suspend/resume, record DSI/backlight and regulator consumers before off, off, and after wake. Keep I²C writes out of routine diagnosis.

### Fork branches

Kernel fork: https://github.com/caio-brendo/sm7150-mainline-linux.

- `davinci/goodix-gt9886-touch`: driver commit plus Samsung davinci DTS commit.
- `davinci/mainline-custom`: touch branch plus separate qg/smbx commit and this knowledge/config commit.

The fork's current `main` is not an ancestor of the selected kernel base. These new branches are rooted at upstream; do not force-push or rewrite `main`.

## SHA-256 references

| Artifact | SHA-256 |
|---|---|
| Validated `vmlinuz-touch-test` | `a1afa83bb7496de9fae4eb7c50d3a0b0853632b219272b85eaa459921bfe9c02` |
| Validated installed `sm7150-xiaomi-davinci-touch-panel-test.dtb` | `acade9152741fd589e00c61519645db52a3a2d4449e025dc0ccb6469d8330680` |
| Fallback `sm7150-xiaomi-davinci-battery-final.dtb` | `2561942b2fc730bd1431d49465ef8584e84550ab51b9a9c3d5bf6c72f66187b5` |
| Reference `.config` | `a2608c6a478effe8fbbc3a849859a4d466c8dcf5f37810ced77fe54bfe4ed41b` |
| Archived Goodix patch | `e1e687ef15513e9897c4d338c1f54a741aef4f765be903f6b7ecc8dbbfb802e3` |
| Archived full working-tree diff | `ba1ae139a9400fc04c9c08f0a959875a0fe4f39d7ce990288196b7dc104ece28` |
| Archived final panel DTS | `d5f19022403e1ff6e6ebb4dd28acbe9a7d10c85ebcf7b8fcec43ab911ce73f0c` |

The source-built Samsung DTB has SHA-256 `7438f24e89dd29b821096089a769448d75099b80fad3da01458c822d54f805ea` and totalsize 96,816 bytes. Its full blob differs from the archived test DTB (100,042 bytes), while `i2c@a84000`, `goodix@5d`, touch pinctrl, `panel@0` and resolved regulator nodes compare equivalent. The targeted `make ... qcom/sm7150-xiaomi-davinci-samsung.dtb` completed without warnings. Full `dtc -I dtb -O dts` inspection emits existing warnings elsewhere (duplicate alternative GENI unit addresses, interrupt-provider cells, and unrelated graph/address-size checks); the build target emitted none after using `&touchscreen` for the existing Goodix node.