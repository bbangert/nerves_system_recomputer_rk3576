# Nerves System for the Seeed reComputer RK3576 Module Dev Kit

A [Nerves](https://nerves-project.org) system for the Seeed reComputer
RK3576 Module Dev Kit: Seeed's RK3576 eMMC system-on-module on the
"reComputer RK3576 IO Board V1.0". Rockchip RK3576 (4x Cortex-A72 +
4x Cortex-A53, Mali-G52 MC3), one Gigabit Ethernet port, WuQi WQ9201S
WiFi/Bluetooth, HDMI and DisplayPort (Type-C), a microSD slot and an M.2
M-key slot. It boots from the SoM's eMMC and uses the Rockchip vendor
kernel and mainline U-Boot.

**Status: nothing has been booted on hardware with this system yet.** The
build configuration, boot chain and first-flash path were written against
sources and the stock board; only the read-only MaskROM steps were
exercised on a real board. Every row of the hardware table below is
"Untested".

## Which board this is

This system is for the **module** kit: an RK3576 eMMC SoM plugged into the
IO board, kernel device tree `rk3576-recomputer-rk3576-module-devkit`.

Seeed also sells an older, similarly named all-in-one **"reComputer RK3576
Dev Kit"** (SPI NOR flash, two Gigabit Ethernet ports, AIC8800 WiFi). It is
a **different board and is not supported** by this system. Armbian's
mainline device tree and U-Boot files for "reComputer RK3576" describe that
board, not this one.

Do not tell the two apart by the kernel's DT `model` string: the module
kit's stock device tree reports "ReComputer RK3576 Dev Kit" as well. Look
for the absence of SPI NOR and for a single Ethernet port instead.

The board this was developed on shipped with Armbian and a vendor U-Boot
(Radxa `next-dev-v2024.10` plus Seeed patches) on the eMMC.

## Boot architecture

The RK3576 BootROM tries eMMC, then the SD card, then USB MaskROM. The
eMMC SoM has no SPI NOR (the footprint is unpopulated), so the whole boot
chain lives on the eMMC. The IO board's BOOT key straps the board into
MaskROM. The BootROM always runs first, so a bad write to the eMMC is
always recoverable over USB.

```
RK3576 BootROM (eMMC -> SD -> USB MaskROM)
  └─ idbloader.img @ LBA 64      DDR init (rkbin TPL) + U-Boot SPL
      └─ u-boot.itb @ LBA 16384  U-Boot proper + BL31 (FIT)
          └─ Nerves env, first 128 KiB of GPT p1 @ byte 1 MiB
              └─ nerves_boot: Image.<slot> + dtb from p2 (FAT bootfs)
                  └─ squashfs rootfs p3 (A) or p4 (B), root=PARTUUID=<slot GUID>
```

- **U-Boot** is mainline v2027.01-rc3 built by Buildroot from
  `generic-rk3576_defconfig` plus `uboot/emmc.fragment`. There is no
  board-specific U-Boot support for this SoM and nobody is known to have
  booted mainline U-Boot on it before; this is the largest unproven part
  of the system.
- **rkbin blobs** (committed under `uboot/rkbin/`, packed by binman): DDR
  init `rk3576_ddr_lp4_2112MHz_lp5_2736MHz_v1.08.bin` (the build the
  factory loader carries) and BL31 `rk3576_bl31_v1.24.elf`. Provenance and
  hashes: `uboot/rkbin/README.md`.
- **Loader offsets** (512-byte sectors): `idbloader.img` at sector 64 and
  `u-boot.itb` at sector 16384, both raw and outside every partition.
  binman's combined `u-boot-rockchip.bin` is not used: its padding would
  overwrite the env.
- **Env**: a single raw 128 KiB copy at byte 1 MiB of the eMMC user area
  (start of GPT p1). A missing or corrupt env makes U-Boot fall back to its
  default environment, whose `bootcmd` is `bootflow scan`; that boots
  `extlinux/extlinux.conf` from bootfs.
- **A/B and validation** follow the standard Nerves model. Upgrades write
  only the inactive slot. New firmware boots unvalidated and U-Boot
  reverts to the previous slot unless the application calls
  `Nerves.Runtime.validate_firmware/0`. A fresh `complete` flash is marked
  validated. The extlinux fallback always names the last validated slot.
- **The loader is written only by the fwup `complete` task** (factory
  flash) and by the opt-in `recomputer-bootloader` tool. An OTA upgrade
  never writes below sector 32768 except the env block: the loader has no
  A/B copy, so a power cut while it is written would need MaskROM
  recovery.
- Linux never mounts bootfs; only U-Boot and fwup touch it.

The breadcrumb scheme and the reasoning behind each choice are in
[uboot/README.md](uboot/README.md).

### eMMC layout

512-byte sectors; the disk is `/dev/mmcblk0` in Linux and `mmc 0` in
U-Boot.

| Region | Start (LBA) | Byte offset | Size | Contents |
| --- | --- | --- | --- | --- |
| MBR + GPT | 0 | 0 | 34 sectors | protective MBR + primary GPT |
| `idbloader.img` | 64 | 32 KiB | up to 992 KiB | DDR init + SPL (raw) |
| p1 `env` | 2048 | 1 MiB | 1 MiB | Nerves U-Boot env in the first 128 KiB |
| `u-boot.itb` | 16384 | 8 MiB | up to 8 MiB | U-Boot proper + BL31 (raw) |
| p2 `bootfs` (FAT) | 32768 | 16 MiB | 256 MiB | `Image.a/b`, per-slot dtbs, `extlinux/` |
| p3 `rootfs-a` | 557056 | 272 MiB | 512 MiB | squashfs |
| p4 `rootfs-b` | 1605632 | 784 MiB | 512 MiB | squashfs |
| p5 `data` (ext4) | 2654208 | 1296 MiB | 512 MiB minimum | application data, mounted at `/data` |

`data` is marked `expand`: fwup grows it to the end of the disk when it
writes a device directly. An image file, as used for the MaskROM flash
below, keeps the 512 MiB minimum.

## Hardware support

**Nothing in this table has been run on hardware.** "Untested" means the
driver or device-tree node is expected to be in this build, not that it
works. The notes say what is configured.

| Feature | Status | Notes |
| --- | --- | --- |
| Ethernet | Untested | One GbE: GMAC0 + Realtek RTL8211F (`CONFIG_REALTEK_PHY`). MAC: nothing reads the EEPROM's address (gmac0 has no nvmem cell and vendor storage is off). U-Boot's `misc_init_r` should derive a stable, locally administered `ethaddr` from the SoC's OTP cpuid and write it into the kernel DT; if that fails the kernel picks a random MAC on every boot. Unverified. The factory image uses the EEPROM MAC; matching it is not implemented |
| WiFi (WQ9201S) | Untested | WuQi WQ9201S on SDIO. Out-of-tree `wq_wlan` driver and firmware from `package/wq9201s`. Not autoloaded: `wq9201s-load` loads `hci_uart` and `wq_wlan` in the background from an erlinit `--pre-run-exec` hook (erlinit keeps only one, so a product layer adding its own must call this script) |
| Bluetooth | Untested | WQ9201S, H4 over UART4 (`/dev/ttyS4`). The base provides `hci_uart` and the H4 line discipline only; BlueZ and the attach step are not part of this system, so a product layer must do them (after `wlan0` exists, since the WiFi driver downloads the BT firmware) |
| eMMC | Untested | Boot and system disk (`mmcblk0`). The kernel's Rockchip vendor-storage options are off so the kernel cannot write into the loader area |
| microSD | Untested | Slot on the IO board; the BootROM tries it only when the eMMC has no valid ID block |
| RTC (PCF85063) | Untested | `CONFIG_RTC_DRV_PCF85063` |
| EEPROM | Untested | 24C32 holding serial number and MAC; `CONFIG_EEPROM_AT24`. Nothing in this system reads it |
| Watchdog | Untested | The device-tree patch enables the `wdt` node for `nerves_heart`. Applications must complete the heart init handshake or heart reboots the board |
| Fan | Untested | `pwm-fan` with tach in the device tree; `CONFIG_SENSORS_PWM_FAN` |
| User LED | Untested | `user-led` (GPIO0_B5, active high); the U-Boot script switches it on, Linux has the heartbeat trigger built in |
| HDMI | Untested | Kernel framebuffer console on `tty1`; a KMS application takes the display over |
| DP / Type-C | Untested | The Type-C port is OTG with DisplayPort alt-mode (AW35615 controller). Neither function has been checked |
| USB host | Untested | USB2 hub on the IO board |
| Audio (ES8311) | Untested | Codec is in the device tree; ALSA utilities are included |
| GPU (Mali-G52 MC3) | Untested | Vendor Bifrost kernel driver + libmali g29p1 (GBM) + `kmscube` |
| NPU (RKNPU) | Untested | Kernel driver plus librknnrt 2.3.2 (`package/librknnrt`) |
| RGA / MPP | Untested | The vendor kernel carries the RGA driver; no MPP userspace is built here |
| PCIe M.2 M-key | Untested | PCIe0 is in the vendor device tree; on the development board the slot is occupied by an RK1820 |
| Cameras / CSI | Not supported | Not configured: camera sensor drivers are not built |
| RK1820 accelerator | Not supported | Not configured: no endpoint-mode kernel support or firmware in this system |

Kernel: [armbian/linux-rockchip](https://github.com/armbian/linux-rockchip)
branch `rk-6.1-rkr7.2` (6.1.172), pinned by commit in `nerves_defconfig`.
The board's device tree is already in that tree; `linux/0001` only enables
the watchdog node. The configuration is the in-tree `rockchip_linux_defconfig`
plus `linux/rk3576.config` and `linux/nerves.config`.

## Building

Linux (or the Nerves Docker build environment) is required:

```sh
mix deps.get
mix compile
```

### Using in an application

The package is not on Hex and no prebuilt artifact is published yet; depend
on this repository and build the system from source (takes a long time
cold):

```elixir
@all_targets [:recomputer_rk3576]

# in deps():
{:nerves_system_recomputer_rk3576,
 github: "bbangert/nerves_system_recomputer_rk3576",
 runtime: false, targets: :recomputer_rk3576, nerves: [compile: true]}
```

Then set the target for every mix command:

```sh
export MIX_TARGET=recomputer_rk3576
mix deps.get
mix firmware
```

## First flash over MaskROM

The eMMC is flashed from a host over USB in MaskROM mode; `mix burn` does
not apply. The read-only steps (`ld`, `db`, `cs`, `rl`, `rd`) were
exercised on a real board. **The `wl` write steps have not yet been
exercised on hardware.**

1. Build the image from the firmware (`complete` writes the loader, the
   env and slot A):

   ```sh
   fwup -a -d recomputer.img -t complete -i <firmware>.fw
   ```

2. Hold the BOOT key on the IO board while applying power, with the Type-C
   OTG port connected to the host. The board enumerates as `2207:350e`.

3. Flash:

   ```sh
   rkdeveloptool ld                                          # lists a Maskrom device
   rkdeveloptool db uboot/rk3576_spl_loader_v1.09.108.bin    # runs in RAM, writes nothing
   rkdeveloptool cs 1                                        # 1 = eMMC (2 = SD, 9 = SPI NOR)
   rkdeveloptool wl 0 recomputer.img
   rkdeveloptool rd                                          # reset
   ```

Notes:

- Debian's packaged `rkdeveloptool` has no `cs` command. Build upstream
  master from https://github.com/rockchip-linux/rkdeveloptool (the
  read-only run used commit `304f073`).
- Seeed's own published `rk3576_spl_loader_v1.03.102.bin` is truncated on
  their server (182460 of 750016 bytes) and fails the tool's CRC check.
  This repository ships a loader that works with the tool instead,
  `uboot/rk3576_spl_loader_v1.09.108.bin` (Rockchip rkbin components,
  `LICENSES/LICENSE.rockchip-rkbin`).
- With this loader, read-back (`rl`) is only valid below sector 65536
  (32 MiB). Beyond it the tool returns 0xCC filler with a success exit
  code, and a read window that touches that range comes back as filler
  entirely, so keep windows well below it. Only the GPT, the loader, the
  env and the first part of bootfs can be verified by read-back; the
  rootfs and data partitions cannot.
- To rewrite only the loader: `wl 64 idbloader.img` and
  `wl 16384 u-boot.itb`, both from the build's `images/`.

### UMS alternative

Upstream `generic-rk3576_defconfig` is expected to enable Rockusb and UMS,
but this was not confirmed against this build's U-Boot `.config`, and the
board boots with `BOOTDELAY=-2`: U-Boot never stops at a prompt. With no
serial console there is no documented way to reach a U-Boot shell, so UMS
is not a supported flashing path here. Unverified.

## Debugging without a serial console

The bring-up setup has no UART attached, so the system is built to be
debugged without one:

- **Env breadcrumbs.** U-Boot records `nerves_crumb`, the last boot stage
  reached, in the env before `booti`. It writes the env only when that or
  the A/B state changes, so steady-state boots write nothing and a crumb
  proves only that U-Boot ran since the last flash or state change. Read
  it with `fw_printenv` once Linux is up, or read the env block back
  over MaskROM (`rkdeveloptool rl 2048 256 env.bin`) and decode it. The
  stages and the decode command are in [uboot/README.md](uboot/README.md).
- **HDMI.** The kernel command line ends in `console=tty1`, so
  `/dev/console` and early userspace output appear on HDMI; kernel
  messages go to both the UART and HDMI. The IEx prompt is on `ttyFIQ0`
  (the UART) only.
- **pstore.** After a kernel panic or watchdog reset, the previous boot's
  kernel log is in `/sys/fs/pstore` (mounted by erlinit). It survives only
  a warm reset, and whether the loader leaves that RAM intact is
  unverified.
- **User LED.** Dark: the U-Boot script never ran. Steady: it ran but no
  kernel took the LED. Blinking: Linux is running. Whether the pin is in
  GPIO mode at that point is unverified.

Debug UART, for reference only: UART0 at 1500000 8N1 (console `ttyFIQ0`),
on the IO board's 40-pin header: pin 8 TX, pin 10 RX, GND on pins 6, 9 or
14. The logic level was not measured, and the UART was never used in this
bring-up.

## Loader updates and recovery

OTA upgrades never touch the loader. To check or update it from a running
system, use the opt-in tool; the images in the rootfs are the ones this
system release built:

```sh
recomputer-bootloader status        # per image: shipped vs eMMC sha256 (exit 1 if any differs)
recomputer-bootloader update --yes  # write what differs, then read the eMMC back and compare
```

`update` refuses unless the running rootfs is p3 or p4 of the eMMC and the
env names that slot as active and validated. The read-back drops the page
cache and reads with O_DIRECT, so it checks the eMMC itself. Once started it
ignores hangups and Ctrl-C until both images are written and verified. It
has not been run on hardware.

If a loader write goes wrong the board will not boot, but the BootROM
still enters MaskROM: repeat the first-flash steps, or just the two loader
`wl` commands.

**Factory restore:** Seeed's stock image can be written back over MaskROM
with the same `ld` / `db` / `cs 1` / `wl 0` / `rd` sequence, using
Seeed's own whole-disk image. The read-back limit above applies to
verifying it.

## Licenses and provenance

This system is derived from
[bbangert/nerves_system_rock_4d](https://github.com/bbangert/nerves_system_rock_4d)
v0.2.5 (originally
[isaiahdw/nerves_system_rock_4d](https://github.com/isaiahdw/nerves_system_rock_4d),
for the Radxa ROCK 4D); the build scaffolding, fwup configuration and
kernel patch originate there.

The WQ9201S WiFi/BT driver is GPL-2.0 (c) WuQi Micro, built from Seeed's
`wq9201s-wifi-bt-dkms`. Its firmware (`wq9201_*.bin`) and
`wq_wlan_settings.ini` are WuQi proprietary binaries, redistributed under
Seeed's vendor permission for use with WQ9201S modules. The Rockchip DDR
and BL31 blobs, libmali and librknnrt are proprietary as well. See
[NOTICE](NOTICE) and `LICENSES/LICENSE.wq9201s` for the licensing map;
built firmware images contain proprietary firmware alongside GPL
components.
