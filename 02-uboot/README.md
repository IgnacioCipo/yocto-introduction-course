# Homework — Rpi: U-Boot Build from Source
Goal: build U-Boot from upstream source for your Raspberry Pi, prepare the remaining boot binaries, flash a bootable SD card, and confirm U-Boot starts on the board over the serial console.

# Part 1 - Build the binaries

## Task 1.1 — Clone source
**Question:** What is the trade-off between a full clone and a shallow, single-branch clone?
- Full clone: contains complete history, larger size, slower download, allows exploring all branches.
- Shallow clone: smaller size, faster, single branch only. Use shallow when you just need to build one specific version.

## Task 1.2 — Identify your board
- **Architecture:** 64-bit ARM (aarch64)
- **Defconfig name:** `rpi_4_defconfig`

## Task 1.3 — Cross-compiler
- **Decision:** Raspberry Pi 4 is 64-bit, so it needs the ARM64 cross-compiler (`aarch64-linux-gnu-`)

## Task 1.4 & 1.5 — Build configuration
Used `make O=build rpi_4_defconfig` and set environment variables:
- `CROSS_COMPILE=aarch64-linux-gnu-`
- `ARCH=arm64`

## Task 1.6 — Build outputs
**Question:** DTB filename pattern and example.
- **Pattern:** `bcm<chip_id>-rpi-<model>-<variant>.dtb`
- **Rpi 4:** `bcm2711-rpi-4-b.dtb`
- **Rpi 2 Model B:** `bcm2836-rpi-2-b.dtb`

Outputs collected:
- `u-boot.bin` (U-Boot binary)
- `bcm2711-rpi-4-b.dtb` (device tree blob)

# Part 2 - Prepare binaries and flash SD card

## Task 2.1 & 2.2 — Firmware blobs
**Question:** Which files does Rpi 4 need? Why is `start*.elf` different?

For **Rpi 4:**
- ✅ `start4.elf` and `fixup4.dat` (required GPU firmware pair)
- ❌ `bootcode.bin` (NOT needed—Rpi 4 has built-in bootloader)
- ✅ `disable-bt.dtbo` (disable Bluetooth to free UART)

**Why different names:** Each Rpi generation has different GPU, so firmware is model-specific. Rpi 4 uses `start4.elf`, older models use `start.elf` or `start_x.elf`.

## Task 2.3 — config.txt
Created with:
```
enable_uart=1
kernel=u-boot.bin
arm_64bit=1
dtoverlay=disable-bt
```

## Task 2.4 & 2.5 — SD card flashing
All required files are place in 02-uboot/artifacts/

I don't have a raspberry pi board so I used qemu.

## Task 2.6 — Boot result
I don't have a raspberry pi board so I used qemu.

# Serial output
For this task I used qemu because I don't have a raspberry pi board currently.

### Command executed 
```../qemu-11.0.3/qemu-out/usr/local/bin/qemu-system-aarch64 -M raspi4b -kernel u-boot.bin -dtb bcm2711-rpi-4-b.dtb -display none -serial null -serial mon:stdio```

### Serial output
```
qemu-system-aarch64: warning: bcm2711 dtc: brcm,bcm2711-pcie has been disabled!
qemu-system-aarch64: warning: bcm2711 dtc: brcm,bcm2711-rng200 has been disabled!
qemu-system-aarch64: warning: bcm2711 dtc: brcm,bcm2711-thermal has been disabled!
qemu-system-aarch64: warning: bcm2711 dtc: brcm,bcm2711-genet-v5 has been disabled!


U-Boot 2024.10 (Dec 22 2026 - 08:24:47 -0300)

DRAM:  960 MiB
RPI 4 Model B (0xb03115)
Core:  173 devices, 14 uclasses, devicetree: board
MMC:   mmc@7e300000: 0, mmc@7e340000: 1
Loading Environment from FAT... MMC: no card present
** Bad device specification mmc 0 **
In:    serial,usbkbd
Out:   serial,vidconsole
Err:   serial,vidconsole
Net:   No ethernet found.

starting USB...
Bus usb@7e980000: USB DWC2
scanning bus usb@7e980000 for devices... 1 USB Device(s) found
       scanning usb for storage devices... 0 Storage Device(s) found
Hit any key to stop autoboot:  0 
MMC: no card present
MMC: no card present
No EFI system partition
No EFI system partition
Failed to persist EFI variables
Missing RNG device for EFI_RNG_PROTOCOL
MMC: no card present
MMC: no card present
MMC: no card present
MMC: no card present
MMC: no card present
MMC: no card present
MMC: no card present
MMC: no card present
No ethernet found.
No ethernet found.
U-Boot> ls
ls - list files in a directory (default /)

Usage:
ls <interface> [<dev[:part]> [directory]]
    - List files in directory 'directory' of partition 'part' on
      device type 'interface' instance 'dev'.
```
### printenv command output
``` 
U-Boot> printenv
arch=arm
baudrate=115200
board=rpi
board_name=4 Model B
board_rev=0x11
board_rev_scheme=1
board_revision=0xB03115
boot_targets=mmc usb pxe dhcp
bootcmd=bootflow scan
bootdelay=2
cpu=armv8
dhcpuboot=usb start; dhcp u-boot.uimg; bootm
ethaddr=52:54:00:12:34:57
fdt_addr=8000000
fdt_addr_r=0x02600000
fdt_high=ffffffffffffffff
fdtcontroladdr=3bb30fc0
fdtfile=broadcom/bcm2711-rpi-4-b.dtb
initrd_high=ffffffffffffffff
kernel_addr_r=0x00080000
loadaddr=0x1000000
preboot=pci enum; usb start;
pxefile_addr_r=0x02500000
ramdisk_addr_r=0x02700000
scriptaddr=0x02400000
serial#=0000000000000000
soc=bcm283x
stderr=serial,vidconsole
stdin=serial,usbkbd
stdout=serial,vidconsole
usb_ignorelist=0x1050:*,
usbethaddr=52:54:00:12:34:57
vendor=raspberrypi

Environment size: 742/16380 bytes
U-Boot> 
```