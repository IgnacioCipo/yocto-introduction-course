# Lesson 3 - The Linux Kernel

## The goal
Build your own Linux kernel for the Raspberry Pi 4, boot it on the board, and prove the running kernel is the one you compiled.

## 1 - Get the right source
We need vendor/downstream tree. I am using branch rpi-6.18.y 

## 2 - Configure it for this board 
I am using a Raspberry Pi 3 B plus. 

## 3 - Make it identifiably yours

## 4 - Cross compile

## 5 - Deploy to the card



## Steps

- export ARCH=arm64
- export CROSS_COMPILE=aarch64-linux-
- export PATH="/home/cipo/Documents/courses/IomicoYocto/linux/../aarch64--glibc--stable-2026.08-1/bin:$PATH"
- cd linux (rpi-6.18.y)
- make bcm2711_defconfig. Output: 
```
  HOSTCC  scripts/basic/fixdep
  HOSTCC  scripts/kconfig/conf.o
  HOSTCC  scripts/kconfig/confdata.o
  HOSTCC  scripts/kconfig/expr.o
  LEX     scripts/kconfig/lexer.lex.c
  YACC    scripts/kconfig/parser.tab.[ch]
  HOSTCC  scripts/kconfig/lexer.lex.o
  HOSTCC  scripts/kconfig/menu.o
  HOSTCC  scripts/kconfig/parser.tab.o
  HOSTCC  scripts/kconfig/preprocess.o
  HOSTCC  scripts/kconfig/symbol.o
  HOSTCC  scripts/kconfig/util.o
  HOSTLD  scripts/kconfig/conf
#
# configuration written to .config
#
```
- make menuconfig - I had an error here:
```
*
* Unable to find the ncurses package.
* Install ncurses (ncurses-devel or libncurses-dev
* depending on your distribution).
*
* You may also need to install pkg-config to find the
* ncurses installed in a non-default location.
*
make[2]: *** [scripts/kconfig/Makefile:234: scripts/kconfig/mconf-libs] Error 1
make[1]: *** [/home/cipo/Documents/courses/IomicoYocto/linux/Makefile:755: menuconfig] Error 2
make: *** [Makefile:248: __sub-make] Error 2
```
I fixed it installing: 
```sudo apt install -y libncurses-dev pkg-config```

After installing those packages it worked successfully.

- Executed ```make ARCH=arm64 CROSS_COMPILE=aarch64-linux- savedefconfig```
And saved that defconfig inside 03-kernel folder. 

- ```make prepare``` 

- make -s kernelrelease

``` 6.18.70-v8-IgnacioCipolatti+```

- ``` make savedefconfig && wc -l .config defconfig``` 

9980 .config

1818 defconfig

11798 total

- ``` make -j10``` 
Optiones appeared: 
```
make -j10
  SYNC    include/config/auto.conf
*
* Restart config...
*
*
* General setup
*
Compile also drivers which will not load (COMPILE_TEST) [N/y/?] n
Compile the kernel with warnings as errors (WERROR) [N/y/?] n
Local version - append to kernel release (LOCALVERSION) [-v8-IgnacioCipolatti] -v8-IgnacioCipolatti
Automatically append version information to the version string (LOCALVERSION_AUTO) [N/y/?] n
Build ID Salt (BUILD_SALT) [] 
Kernel compression mode
> 1. Gzip (KERNEL_GZIP) (NEW)
  2. Bzip2 (KERNEL_BZIP2) (NEW)
  3. LZMA (KERNEL_LZMA) (NEW)
  4. XZ (KERNEL_XZ) (NEW)
  5. LZO (KERNEL_LZO) (NEW)
  6. LZ4 (KERNEL_LZ4) (NEW)
  7. ZSTD (KERNEL_ZSTD) (NEW)
choice[1-7?]: 1
Default init path (DEFAULT_INIT) [] 
Default hostname (DEFAULT_HOSTNAME) [(none)] (none)
System V IPC (SYSVIPC) [Y/n/?] y
POSIX Message Queues (POSIX_MQUEUE) [Y/n/?] y
General notification queue (WATCH_QUEUE) [N/y/?] n
Enable process_vm_readv/writev syscalls (CROSS_MEMORY_ATTACH) [Y/n/?] y
Auditing support (AUDIT) [Y/?] y
*
* Timers subsystem
*
Timer tick handling
  1. Periodic timer ticks (constant rate, no dynticks) (HZ_PERIODIC)
> 2. Idle dynticks system (tickless idle) (NO_HZ_IDLE)
  3. Full dynticks system (tickless) (NO_HZ_FULL)
choice[1-3?]: 2
Old Idle dynticks config (NO_HZ) [Y/n/?] y
High Resolution Timer Support (HIGH_RES_TIMERS) [Y/n/?] y
Clocksource watchdog maximum allowable skew (in microseconds) (CLOCKSOURCE_WATCHDOG_MAX_SKEW_US) [125] (NEW) 
``` 
Accepted all the configurations with "make olddefconfig". Again "make -j10", it failed, i had to install some dependencies: 
``` sudo apt install libelf-dev ```

- ``` make -j10 ``` 

- cd /linux/arch/arm64/boot and ``` file Image ```, output:

```
file Image
Image: Linux kernel ARM64 boot executable Image, little-endian, 4K pages
```


``` sudo cp Image /mnt/boot/ ```

- Put the SD card in the Raspberry Pi 3 B plus

1 - fatload mmc 0:1 ${kernel_addr_r} Image
2 - fatload mmc 0:1 ${fdt_addr_r} bcm2710-rpi-3-b-plus.dtb
3 - setenv bootargs "8250.nr_uarts=1 root=/dev/mmcblk0p2 rootwait console=ttyS0,115200n8"
4 - booti ${kernel_addr_r} - ${fdt_addr_r} 

Boot logs: 
```
[09:19:13.884] Connected to /dev/ttyUSB0


U-Boot 2024.10IgnacioCipolatti (Dec 29 2026 - 23:39:17 -0300)

DRAM:  948 MiB
RPI 3 Model B+ (0xa020d4)
Core:  88 devices, 13 uclasses, devicetree: board
MMC:   mmc@7e202000: 0, mmcnr@7e300000: 1
Loading Environment from FAT... Unable to read "uboot.env" from mmc0:1... 
In:    serial,usbkbd
Out:   serial,vidconsole
Err:   serial,vidconsole
Net:   No ethernet found.

starting USB...
Bus usb@7e980000: USB DWC2
scanning bus usb@7e980000 for devices... 4 USB Device(s) found
       scanning usb for storage devices... 0 Storage Device(s) found
Hit any key to stop autoboot:  0 
U-Boot> fatload mmc 0:1 ${kernel_addr_r} Image
25713152 bytes read in 2132 ms (11.5 MiB/s)
U-Boot> fatload mmc 0:1 ${fdt_addr_r} bcm2710-rpi-3-b-plus.dtb
35272 bytes read in 5 ms (6.7 MiB/s)
U-Boot> setenv bootargs "8250.nr_uarts=1 root=/dev/mmcblk0p2 rootwait console=ttyS0,115200n8"
U-Boot> booti ${kernel_addr_r} - ${fdt_addr_r}
Moving Image from 0x80000 to 0x200000, end=1b20000
## Flattened Device Tree blob at 02600000
   Booting using the fdt blob at 0x2600000
Working FDT set to 2600000
   Using Device Tree in place at 0000000002600000, end 000000000260b9c7
Working FDT set to 2600000

Starting kernel ...

[    0.000000] Booting Linux on physical CPU 0x0000000000 [0x410fd034]
[    0.000000] Linux version 6.18.70-v8-IgnacioCipolatti+ (cipo@cipo-desktop) (aarch64-linux-gcc.br_real (toolchains.bootlin.com 2026.08-1) 15.3.0, GNU ld (GNU Binutils) 2.45.1) #5 SMP PREEMPT Thu Dec 31 09:14:41 -03 2026
[    0.000000] KASLR enabled
[    0.000000] Machine model: Raspberry Pi 3 Model B Plus Rev 1.4
[    0.000000] efi: UEFI not found.
[    0.000000] Reserved memory: created CMA memory pool at 0x0000000037400000, size 64 MiB
[    0.000000] OF: reserved mem: initialized node linux,cma, compatible id shared-dma-pool
[    0.000000] OF: reserved mem: 0x0000000037400000..0x000000003b3fffff (65536 KiB) map reusable linux,cma
[    0.000000] NUMA: Faking a node at [mem 0x0000000000000000-0x000000003b3fffff]
[    0.000000] NODE_DATA(0) allocated [mem 0x371ff580-0x372022ff]
[    0.000000] Zone ranges:
[    0.000000]   DMA      [mem 0x0000000000000000-0x000000003b3fffff]
[    0.000000]   DMA32    empty
[    0.000000]   Normal   empty
[    0.000000] Movable zone start for each node
[    0.000000] Early memory node ranges
[    0.000000]   node   0: [mem 0x0000000000000000-0x000000003b3fffff]
[    0.000000] Initmem setup node 0 [mem 0x0000000000000000-0x000000003b3fffff]
[    0.000000] On node 0, zone DMA: 19456 pages in unavailable ranges
[    0.000000] percpu: Embedded 33 pages/cpu s96664 r8192 d30312 u135168
[    0.000000] Detected VIPT I-cache on CPU0
[    0.000000] CPU features: kernel page table isolation forced ON by KASLR
[    0.000000] CPU features: detected: Kernel page table isolation (KPTI)
[    0.000000] CPU features: detected: ARM erratum 843419
[    0.000000] CPU features: detected: ARM erratum 845719
[    0.000000] alternatives: applying boot alternatives
[    0.000000] Kernel command line: 8250.nr_uarts=1 root=/dev/mmcblk0p2 rootwait console=ttyS0,115200n8
[    0.000000] printk: log buffer data + meta data: 131072 + 458752 = 589824 bytes
[    0.000000] Dentry cache hash table entries: 131072 (order: 8, 1048576 bytes, linear)
[    0.000000] Inode-cache hash table entries: 65536 (order: 7, 524288 bytes, linear)
[    0.000000] Fallback order for Node 0: 0 
[    0.000000] Built 1 zonelists, mobility grouping on.  Total pages: 242688
[    0.000000] Policy zone: DMA
[    0.000000] mem auto-init: stack:all(zero), heap alloc:off, heap free:off
[    0.000000] SLUB: HWalign=64, Order=0-3, MinObjects=0, CPUs=4, Nodes=1
[    0.000000] ftrace: allocating 47216 entries in 186 pages
[    0.000000] ftrace: allocated 186 pages with 5 groups
[    0.000000] rcu: Preemptible hierarchical RCU implementation.
[    0.000000] rcu: 	RCU event tracing is enabled.
[    0.000000] 	Trampoline variant of Tasks RCU enabled.
[    0.000000] 	Rude variant of Tasks RCU enabled.
[    0.000000] 	Tracing variant of Tasks RCU enabled.
[    0.000000] rcu: RCU calculated value of scheduler-enlistment delay is 25 jiffies.
[    0.000000] RCU Tasks: Setting shift to 2 and lim to 1 rcu_task_cb_adjust=1 rcu_task_cpu_ids=4.
[    0.000000] RCU Tasks Rude: Setting shift to 2 and lim to 1 rcu_task_cb_adjust=1 rcu_task_cpu_ids=4.
[    0.000000] RCU Tasks Trace: Setting shift to 2 and lim to 1 rcu_task_cb_adjust=1 rcu_task_cpu_ids=4.
[    0.000000] NR_IRQS: 64, nr_irqs: 64, preallocated irqs: 0
[    0.000000] Root IRQ handler: bcm2836_arm_irqchip_handle_irq
[    0.000000] rcu: srcu_init: Setting srcu_struct sizes based on contention.
[    0.000000] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 7645041785100000 ns
[    0.000000] arch_timer: cp15 timer running at 19.20MHz (phys).
[    0.000000] clocksource: arch_sys_counter: mask: 0xffffffffffffff max_cycles: 0x46d987e47, max_idle_ns: 440795202767 ns
[    0.000001] sched_clock: 56 bits at 19MHz, resolution 52ns, wraps every 4398046511078ns
[    0.000229] Console: colour dummy device 80x25
[    0.000308] Calibrating delay loop (skipped), value calculated using timer frequency.. 38.40 BogoMIPS (lpj=76800)
[    0.000318] pid_max: default: 32768 minimum: 301
[    0.000403] LSM: initializing lsm=capability
[    0.000534] VFS: Disk quotas dquot_6.6.0
[    0.000544] VFS: Dquot-cache hash table entries: 512 (order 0, 4096 bytes)
[    0.000589] Mount-cache hash table entries: 2048 (order: 2, 16384 bytes, linear)
[    0.000608] Mountpoint-cache hash table entries: 2048 (order: 2, 16384 bytes, linear)
[    0.002894] rcu: Hierarchical SRCU implementation.
[    0.002904] rcu: 	Max phase no-delay instances is 1000.
[    0.003123] Timer migration: 1 hierarchy levels; 8 children per group; 1 crossnode level
[    0.004410] EFI services will not be available.
[    0.004697] smp: Bringing up secondary CPUs ...
[    0.005213] Detected VIPT I-cache on CPU1
[    0.005361] CPU1: Booted secondary processor 0x0000000001 [0x410fd034]
[    0.006119] Detected VIPT I-cache on CPU2
[    0.006229] CPU2: Booted secondary processor 0x0000000002 [0x410fd034]
[    0.006866] Detected VIPT I-cache on CPU3
[    0.006964] CPU3: Booted secondary processor 0x0000000003 [0x410fd034]
[    0.007144] smp: Brought up 1 node, 4 CPUs
[    0.007150] SMP: Total of 4 processors activated.
[    0.007152] CPU: All CPU(s) started at EL2
[    0.007177] CPU features: detected: 32-bit EL0 Support
[    0.007179] CPU features: detected: 32-bit EL1 Support
[    0.007183] CPU features: detected: CRC32 instructions
[    0.007192] CPU features: detected: PMUv3
[    0.007232] alternatives: applying system-wide alternatives
[    0.008442] Memory: 853160K/970752K available (15296K kernel code, 2454K rwdata, 5140K rodata, 2048K init, 513K bss, 46344K reserved, 65536K cma-reserved)
[    0.009039] devtmpfs: initialized
[    0.016165] Enabled cp15_barrier support
[    0.016181] Enabled setend support
[    0.016658] posixtimers hash table entries: 2048 (order: 3, 32768 bytes, linear)
[    0.016743] futex hash table entries: 1024 (65536 bytes on 1 NUMA nodes, total 64 KiB, linear).
[    0.017885] 2G module region forced by RANDOMIZE_MODULE_REGION_FULL
[    0.017923] 0 pages in range for non-PLT usage
[    0.017932] 517856 pages in range for PLT usage
[    0.018171] pinctrl core: initialized pinctrl subsystem
[    0.018758] DMI not present or invalid.
[    0.021684] NET: Registered PF_NETLINK/PF_ROUTE protocol family
[    0.025840] DMA: preallocated 128 KiB GFP_KERNEL pool for atomic allocations
[    0.026592] DMA: preallocated 128 KiB GFP_KERNEL|GFP_DMA pool for atomic allocations
[    0.027343] DMA: preallocated 128 KiB GFP_KERNEL|GFP_DMA32 pool for atomic allocations
[    0.027401] audit: initializing netlink subsys (disabled)
[    0.027659] audit: type=2000 audit(0.024:1): state=initialized audit_enabled=0 res=1
[    0.028154] thermal_sys: Registered thermal governor 'step_wise'
[    0.028189] cpuidle: using governor menu
[    0.028318] hw-breakpoint: found 6 breakpoint and 4 watchpoint registers.
[    0.028412] ASID allocator initialised with 32768 entries
[    0.029064] Serial: AMBA PL011 UART driver
[    0.032062] bcm2835-mbox 3f00b880.mailbox: mailbox enabled
[    0.040545] raspberrypi-firmware soc:firmware: Attached to firmware from 2026-12-11T17:23:39, variant start
[    0.044542] raspberrypi-firmware soc:firmware: Firmware hash is 9c4a9caf04b83a7a8a4abfa032d3b37bc16279fb
[    0.052381] bcm2835-dma 3f007000.dma-controller: DMA legacy API manager, dmachans=0x1
[    0.053308] iommu: Default domain type: Translated
[    0.053320] iommu: DMA domain TLB invalidation policy: strict mode
[    0.054717] SCSI subsystem initialized
[    0.054893] usbcore: registered new interface driver usbfs
[    0.054931] usbcore: registered new interface driver hub
[    0.054968] usbcore: registered new device driver usb
[    0.055317] pps_core: LinuxPPS API ver. 1 registered
[    0.055321] pps_core: Software ver. 5.3.6 - Copyright 2005-2007 Rodolfo Giometti <giometti@linux.it>
[    0.055334] PTP clock support registered
[    0.056404] vgaarb: loaded
[    0.056737] clocksource: Switched to clocksource arch_sys_counter
[    0.063177] NET: Registered PF_INET protocol family
[    0.063470] IP idents hash table entries: 16384 (order: 5, 131072 bytes, linear)
[    0.064526] tcp_listen_portaddr_hash hash table entries: 512 (order: 1, 8192 bytes, linear)
[    0.064595] TCP established hash table entries: 8192 (order: 4, 65536 bytes, linear)
[    0.064662] TCP bind hash table entries: 8192 (order: 6, 262144 bytes, linear)
[    0.064952] TCP: Hash tables configured (established 8192 bind 8192)
[    0.065238] MPTCP token hash table entries: 1024 (order: 3, 24576 bytes, linear)
[    0.065296] UDP hash table entries: 512 (order: 3, 32768 bytes, linear)
[    0.065334] UDP-Lite hash table entries: 512 (order: 3, 32768 bytes, linear)
[    0.065515] NET: Registered PF_UNIX/PF_LOCAL protocol family
[    0.065966] RPC: Registered named UNIX socket transport module.
[    0.065971] RPC: Registered udp transport module.
[    0.065973] RPC: Registered tcp transport module.
[    0.065976] RPC: Registered tcp-with-tls transport module.
[    0.065978] RPC: Registered tcp NFSv4.1 backchannel transport module.
[    0.065991] PCI: CLS 0 bytes, default 64
[    0.072706] kvm [1]: nv: 568 coarse grained trap handlers
[    0.073356] kvm [1]: nv: 664 fine grained trap handlers
[    0.073777] kvm [1]: IPA Size Limit: 40 bits
[    0.075028] kvm [1]: Hyp nVHE mode initialized successfully
[    0.953660] Initialise system trusted keyrings
[    0.954076] workingset: timestamp_bits=42 max_order=18 bucket_order=0
[    0.954813] NFS: Registering the id_resolver key type
[    0.954842] Key type id_resolver registered
[    0.954846] Key type id_legacy registered
[    0.954865] nfs4filelayout_init: NFSv4 File Layout Driver Registering...
[    0.954870] nfs4flexfilelayout_init: NFSv4 Flexfile Layout Driver Registering...
[    0.955596] Key type asymmetric registered
[    0.955608] Asymmetric key parser 'x509' registered
[    0.955668] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 246)
[    0.955902] io scheduler mq-deadline registered
[    0.955907] io scheduler kyber registered
[    0.955928] io scheduler bfq registered
[    0.958076] pinctrl-bcm2835 3f200000.gpio: GPIO_OUT persistence: yes
[    0.961284] ledtrig-cpu: registered to indicate activity on CPUs
[    0.962154] bcm2708_fb soc:fb: FB found 1 display(s)
[    0.967226] Console: switching to colour frame buffer device 82x26
[    0.968568] bcm2708_fb soc:fb: Registered framebuffer for display 0, size 656x416
[    0.968845] simple-framebuffer 3eaf0000.framebuffer: framebuffer at 0x3eaf0000, 0x10a800 bytes
[    0.968853] simple-framebuffer 3eaf0000.framebuffer: format=a8r8g8b8, mode=656x416x32, linelength=2624
[    0.969011] simple-framebuffer 3eaf0000.framebuffer: fb1: simplefb registered!
[    0.975947] Serial: 8250/16550 driver, 1 ports, IRQ sharing enabled
[    0.977493] bcm2835-rng 3f104000.rng: hwrng registered
[    0.977672] random: crng init done
[    0.977729] vc-mem: phys_addr:0x00000000 mem_base=0x00000000 mem_size:0x00000000(0 MiB)
[    0.987251] brd: module loaded
[    0.991802] loop: module loaded
[    0.992428] Loading iSCSI transport class v2.0-870.
[    0.995535] usbcore: registered new interface driver lan78xx
[    0.995585] usbcore: registered new interface driver smsc95xx
[    0.995746] dwc_otg: version 3.00a 10-AUG-2012 (platform bus)
[    1.196140] Core Release: 2.80a
[    1.196149] Setting default values for core params
[    1.196166] Finished setting default values for core params
[    1.396379] Using Buffer DMA mode
[    1.396382] Periodic Transfer Interrupt Enhancement - disabled
[    1.396385] Multiprocessor Interrupt Enhancement - disabled
[    1.396387] OTG VER PARAM: 0, OTG VER FLAG: 0
[    1.396395] Dedicated Tx FIFOs mode
[    1.397631] INFO:: FIQ DMA bounce buffers: virt = ffffffc080612000 dma = 0x00000000f7490000 len=9024
[    1.397657] FIQ FSM acceleration enabled for :
[    1.397657] Non-periodic Split Transactions
[    1.397657] Periodic Split Transactions
[    1.397657] High-Speed Isochronous Endpoints
[    1.397657] Interrupt/Control Split Transaction hack enabled
[    1.397695] INFO:: MPHI regs_base at ffffffc08006d000
[    1.397740] dwc_otg 3f980000.usb: DWC OTG Controller
[    1.397764] dwc_otg 3f980000.usb: new USB bus registered, assigned bus number 1
[    1.397790] dwc_otg 3f980000.usb: irq 74, io mem 0x00000000
[    1.397833] Init: Port Power? op_state=1
[    1.397836] Init: Power Port (0)
[    1.397977] usb usb1: New USB device found, idVendor=1d6b, idProduct=0002, bcdDevice= 6.18
[    1.397984] usb usb1: New USB device strings: Mfr=3, Product=2, SerialNumber=1
[    1.397989] usb usb1: Product: DWC OTG Controller
[    1.397994] usb usb1: Manufacturer: Linux 6.18.70-v8-IgnacioCipolatti+ dwc_otg_hcd
[    1.397998] usb usb1: SerialNumber: 3f980000.usb
[    1.398468] hub 1-0:1.0: USB hub found
[    1.398492] hub 1-0:1.0: 1 port detected
[    1.399876] usbcore: registered new interface driver uas
[    1.399924] usbcore: registered new interface driver usb-storage
[    1.400207] mousedev: PS/2 mouse device common for all mice
[    1.402037] sdhci: Secure Digital Host Controller Interface driver
[    1.402045] sdhci: Copyright(c) Pierre Ossman
[    1.402168] sdhci-pltfm: SDHCI platform and OF driver helper
[    1.402434] hid: raw HID events driver (C) Jiri Kosina
[    1.402535] usbcore: registered new interface driver usbhid
[    1.402538] usbhid: USB HID core driver
[    1.406961] hw perfevents: enabled with armv8_cortex_a53 PMU driver, 7 (0,8000003f) counters available
[    1.407772] NET: Registered PF_PACKET protocol family
[    1.408080] Key type dns_resolver registered
[    1.427183] registered taskstats version 1
[    1.427373] Loading compiled-in X.509 certificates
[    1.435264] Demotion targets for Node 0: null
[    1.435439] Key type .fscrypt registered
[    1.435443] Key type fscrypt-provisioning registered
[    1.441705] uart-pl011 3f201000.serial: cts_event_workaround enabled
[    1.442074] 3f201000.serial: ttyAMA1 at MMIO 0x3f201000 (irq = 99, base_baud = 0) is a PL011 rev2
[    1.442474] serial serial0: tty port ttyAMA1 registered
[    1.443316] bcm2835-aux-uart 3f215040.serial: there is not valid maps for state default
[    1.443674] printk: legacy console [ttyS0] disabled
[    1.444154] 3f215040.serial: ttyS0 at MMIO 0x3f215040 (irq = 71, base_baud = 31250000) is a 16550
[    1.444206] printk: legacy console [ttyS0] enabled
[    1.516850] Indeed it is in host mode hprt0 = 00021501
[    1.523893] bcm2835-wdt bcm2835-wdt: Broadcom BCM2835 watchdog timer
[    1.708745] usb 1-1: new high-speed USB device number 2 using dwc_otg
[    1.718198] bcm2835-power bcm2835-power: Broadcom BCM2835 power domains driver
[    1.737846] Indeed it is in host mode hprt0 = 00001101
[    1.744719] mmc-bcm2835 3f300000.mmcnr: mmc_debug:0 mmc_debug2:0
[    1.989893] usb 1-1: New USB device found, idVendor=0424, idProduct=2514, bcdDevice= b.b3
[    1.995165] mmc-bcm2835 3f300000.mmcnr: DMA channel allocated
[    1.999022] usb 1-1: New USB device strings: Mfr=0, Product=0, SerialNumber=0
[    2.005138] hub 1-1:1.0: USB hub found
[    2.040971] of_cfs_init
[    2.058281] hub 1-1:1.0: 4 ports detected
[    2.063835] of_cfs_init: OK
[    2.548751] usb 1-1.1: new high-speed USB device number 3 using dwc_otg
[    2.552749] clk: Disabling unused clocks
[    2.596375] sdhost-bcm2835 3f202000.mmc: loaded - DMA enabled (>1)
[    2.613393] PM: genpd: Disabling unused power domains
[    2.714546] mmc0: host does not support reading read-only switch, assuming write-enable
[    2.834768] usb 1-1.1: New USB device found, idVendor=0424, idProduct=2514, bcdDevice= [    2.843127] usb 1-1.1: New USB device strings: Mfr=0, Product=0, SerialNumber=0
[    2.843145] mmc0: Problem switching card into high-speed mode!
[    2.855978] check access for rdinit=/init failed: -2, ignoring
[    2.856037] hub 1-1.1:1.0: USB hub found
[    2.861860] mmc0: new SDHC card at address 0001
[    2.870381] hub 1-1.1:1.0: 3 ports detected
[    2.871224] mmcblk0: mmc0:0001 SD32G 28.9 GiB
[    2.881425]  mmcblk0: p1 p2
[    2.884021] mmcblk0: mmc0:0001 SD32G 28.9 GiB
[    2.913157] mmc1: new high speed SDIO card at address 0001
[    3.231727] EXT4-fs (mmcblk0p2): mounted filesystem c164c645-57a7-46ff-a1d8-0b9984f6f1f5 ro with ordered data mode. Quota mode: none.
[    3.231944] dwc_otg_handle_wakeup_detected_intr lxstate = 2
[    3.243445] VFS: Mounted root (ext4 filesystem) readonly on device 179:2.
[    3.256606] devtmpfs: error mounting -2
[    3.264566] Freeing unused kernel memory: 2048K
[    3.268839] Run /sbin/init as init process
[    3.272872] Run /etc/init as init process
[    3.276819] Run /bin/init as init process
[    3.280873] Run /bin/sh as init process
[    3.284741] Kernel panic - not syncing: No working init found.  Try passing init= option to kernel. See Linux Documentation/admin-guide/init.rst for guidance.
[    3.299079] CPU: 2 UID: 0 PID: 1 Comm: swapper/0 Not tainted 6.18.70-v8-IgnacioCipolatti+ #5 PREEMPT 
[    3.308418] Hardware name: Raspberry Pi 3 Model B Plus Rev 1.4 (DT)
[    3.314763] Call trace:
[    3.317231]  show_stack+0x20/0x40 (C)
[    3.320931]  dump_stack_lvl+0x60/0x80
[    3.324632]  dump_stack+0x18/0x24
[    3.327981]  vpanic+0x100/0x2d8
[    3.331154]  panic+0x68/0x70
[    3.334062]  kernel_init+0x144/0x150
[    3.337675]  ret_from_fork+0x10/0x20
[    3.341290] SMP: stopping secondary CPUs
[    3.345262] Kernel Offset: 0x294c600000 from 0xffffffc080000000
[    3.351247] PHYS_OFFSET: 0x0
[    3.354155] CPU features: 0x000000,001a0000,40004000,0400421b
[    3.359972] Memory Limit: none
[    3.363061] ---[ end Kernel panic - not syncing: No working init found.  Try passing init= option to kernel. See Linux Documentation/admin-guide/init.rst for guidance. ]---
``` 