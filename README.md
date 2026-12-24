# zedBSD and Keiland

zedBSD is an operating system written from scratch: a kernel, a hardware abstraction layer (HAL), drivers, a C library, and a base userland. It ships with Keiland, a Wayland-based desktop environment that handles both touch and mouse input and is aimed at tablets and other power-constrained machines. The desktop is not tied to this kernel; Keiland is also built for Linux and FreeBSD.

<div align="center">
  <img src="docs/imgs/screenshot1.png" alt="Screenshot 1" width="80%"><br>
  <hr>
  <img src="docs/imgs/screenshot2.png" alt="Screenshot 2" width="80%"><br>
  <hr>
  <img src="docs/imgs/screenshot3.png" alt="Screenshot 3" width="80%"><br>
</div>

## What is in the repository

- **zedBSD**: kernel, HAL, drivers, libc, and base userland.
- **Keiland**: a Wayland compositor and the client applications for it, plus the desktop server and application toolkit that sit behind them.
- **GPU stack**: a native Vulkan path that does not sit on Linux DRM/KMS (the Linux direct rendering manager and kernel mode setting graphics interfaces) or Mesa, and does not use user-space drivers.
- **Boot disk image**: the `disk` target assembles a bootable image with the kernel, root filesystem, firmware, and bootloader.

The kernel is not derived from existing \*BSD source code. It has its own HAL, and the board support package (BSP) code for each target lives behind it.

## Hardware targets

The build takes a `PLATFORM=` value. Running `make` with no platform prints the list and exits.

Buildable now:

| PLATFORM     | CPU architecture | Board  | Notes                                        |
|--------------|------------------|--------|----------------------------------------------|
| `x86_64`     | x86_64           | pcat   | Generic PC                                   |
| `intelmid64` | x86_64           | pcat   | Intel MID on edk2-intel-mid                  |
| `rpi5`       | arm64            | rpi5   | Raspberry Pi 5                               |
| `rpi4`       | arm64            | rpi4   | Raspberry Pi 4                               |
| `vf2`        | riscv64          | vf2    | StarFive Vision Five 2                       |
| `i386`       | i386             | pcat   | PC/AT                                        |
| `pc9821`     | i386             | pc98   | NEC PC-9821                                  |
| `pc9801ns`   | i386             | pc98   | NEC PC-9801NS                                |

Bootloader code for other machines is present under `bootloader/` (for example `mac68k/` and `sparcv9/`), but those are not build targets yet.

GPU driver work is currently exercised on Intel Gen9 to Gen12 integrated graphics, NVIDIA Turing (GeForce RTX 2070), AMD RDNA (Radeon RX 5600 XT), PowerVR Rogue on the Vision Five 2, and Broadcom VideoCore VI on the Raspberry Pi 4.

## Design

zedBSD uses a layered architecture.

```
+----------------------------------------+
| Desktop Apps                           |
+----------------------------------------+
| Desktop Server (platform-neutral)      |
+----------------------------------------+
| Desktop HAL (OS-dependent)             |
+----------------------------------------+
| Base programs (/bin)                   |
+----------------------------------------+
| Base services (networkd, audiod, ...)  |
+----------------------------------------+
| Modern init (/sbin/init)               |
+----------------------------------------+
| Drivers                                |
+----------------------------------------+
| Kernel (platform-neutral)              |
+----------------------------------------+
| Kernel HAL (CPU + BSP)                 |
+----------------------------------------+
```

A component talks to the layer directly below it and serves the layer directly above it, and dependencies between adjacent layers stay one-to-one. Linux desktops take the opposite approach: many small components with narrow responsibilities, which keeps each part easy to develop but produces many-to-many relationships that are hard to integrate. The layered design here trades that flexibility for a single, tightly coupled desktop at the OS level.

### /sbin/init

- `/sbin/init` reads `/etc/rc.conf` and controls system services.
- `/sbin/service` is a command line client for `init` that also provides an interactive console mode.
- `/etc/rc.conf` is a YAML-like configuration file.

### /sbin/networkd

- `/sbin/networkd` reads `/etc/net.conf` and manages network configuration.
- `/sbin/net` is a Cisco/Juniper-style client for `networkd`, with commands such as `commit confirmed`.
- `/sbin/ifconfig` provides generic network ioctl access.
- `/sbin/wifi` provides WiFi ioctl access.
- `/sbin/dhcpc` is a DHCP client.

### /sbin/audiod

- `/sbin/audiod` is the audio server, with zero-copy playback.
- It also exposes a compatible `libpulse` interface.

### /sbin/volumed

- `/sbin/volumed` manages removable media.

### /sbin/sessiond

- `/sbin/sessiond` is the graphical login and privilege separation manager.
- It integrates with `/sbin/passkey` for FIDO2 (a passwordless authentication standard) login.
- `/bin/wayland` is designed to work as both a login screen and a graphical session.

## Keiland desktop

- The desktop server integrates Wayland, audio, WiFi, Bluetooth, SMS, and image/video media management.
- The compositor supports Touch Mode (single app), Desktop Mode (multiple windows), and Game Mode (direct scanout, where frames go straight to the display without compositing).
- Modes are switched from the touch interface.
- On-screen keyboards and touch-oriented IMEs (input method editors) are integrated.
- One immediate-mode UI toolkit is used for both touch and mouse input.
- GTK and Qt applications work over the standard Wayland protocol.

Keiland implements the Wayland specification and adds extensions that existing compositors do not have. Because the desktop-specific behaviour lives in the Keiland backend, porting it to another OS means writing an OS backend. Applications depend only on `libkeiland`, so they can also be ported to Windows through `libkeiland.dll`.

## In-kernel Vulkan GPU drivers

GPU support is a native, direct Vulkan stack. It does not use Linux DRM/KMS or Mesa, and it does not use user-space drivers or user-space shader compilers. The just-in-time (JIT) shader compiler is small enough to live in the kernel.

**Syscall-level trust.** The driver takes a SPIR-V byte array (SPIR-V is the binary shader format Vulkan consumes). The pointer is validated the same way as any other syscall argument, and the bytecode is checked. There is no GLSL compiler in the stack: applications compile GLSL to SPIR-V in user space, where the GLSL compiler already runs the heavy optimisation passes such as common subexpression elimination. The kernel compiler therefore only does 1-to-N opcode lowering with minimal template-based or peephole optimisation. No dynamic graph rewrites or complex passes run in ring 0.

**Hardware faults.** Bad shaders and infinite loops are caught by the GPU watchdog timer. The driver resets the engine and returns `VK_ERROR_DEVICE_LOST` to the application.

| Vendor     | IP            | Confirmed on            | Notes                                   |
|------------|---------------|-------------------------|-----------------------------------------|
| Imagination| PowerVR       | StarFive Vision Five 2  | Desktop-optimized                       |
| Broadcom   | VideoCore VI  | Raspberry Pi 4          | Desktop-optimized                       |
| Intel      | GEN9 to GEN12 | 6th to 12th Intel Core  | Desktop-optimized                       |
| NVIDIA     | Turing or later | NVIDIA GeForce RTX 2070 | Modest                                  |
| AMD        | RDNA or later | AMD Radeon RX 5600 XT   | Desktop-optimized, gaming work in progress |

## Building from source

The host needs a C compiler (`cc`), a C++ compiler (`c++`), and `python3`, which is what the top-level Makefile invokes. Build output goes to `build/<platform>/`.

```sh
git clone https://github.com/awdemos/zedBSD.git
cd zedBSD

make PLATFORM=rpi5 toolchain-cached   # reuse a prebuilt LLVM toolchain
make PLATFORM=rpi5 sysroot            # libc and headers
make PLATFORM=rpi5 firmware-licenses  # read and accept the firmware licenses
make PLATFORM=rpi5 -j8 disk           # boot disk image
```

Use `toolchain` instead of `toolchain-cached` to build LLVM from source. Other targets: `vmunix` (the kernel), `userland`, `rootfs`, `bootloader`, `firmware`, `libc`, `world`, and `help`.

The build reads one configuration file, `config.mk`, at the repository root; override it with `CONFIGMK=` if you keep several. `config.mk` also sets `KERNEL_LTO` (link time optimisation: `full`, `thin`, or `none`).

## Keiland on Linux

```sh
git clone https://github.com/awdemos/zedBSD.git
cd zedBSD
make keiland-linux
make keiland-linux-install
```

`make keiland-linux` first checks with the package manager (apt, dnf/yum, or pacman) that the packages the build needs are installed. When some are missing, it lists them and, on a terminal, offers to install them with sudo; otherwise it prints the command and stops. After a successful build it offers to install Keiland immediately, which makes `make keiland-linux-install` unnecessary. With `KEILAND_ASK=n` it asks nothing and only prints. The package names are listed in `mk/foreign.mk`.

Then restart your display manager (for example GDM). To run Keiland manually:

```sh
/opt/keiland/bin/keiland-desktop
```

## Keiland on FreeBSD

```sh
git clone https://github.com/awdemos/zedBSD.git
cd zedBSD
make keiland-freebsd
make keiland-freebsd-install
```

As on Linux, `make keiland-freebsd` checks the needed packages with `pkg`, offers to install the missing ones, and offers to install Keiland after a successful build. The package names are in `mk/foreign.mk`.

To run Keiland manually:

```sh
/opt/keiland/bin/keiland-desktop
```

## Repository layout

| Directory            | Description                                            |
|----------------------|--------------------------------------------------------|
| `apps/`              | Standalone applications, including the Win32 browser and terminal |
| `bootloader/`        | Boot stages per machine family (`pcat`, `pc98`, `uefi`, `mac68k`, `sparcv9`, `bios`) |
| `docs/`              | Documentation and images                               |
| `include/`           | Public HAL, kernel, and user ABI interfaces            |
| `mk/`                | Per-platform makefiles (`mk/platform-<name>/Makefile`) and `mk/foreign.mk` |
| `src/`               | Kernel, HAL, drivers, and libc sources                 |
| `tests/`             | Tests                                                  |
| `userland/`          | Userland programs, including `userland/desktop/` (Keiland) |

## Licensing and project hardware

Code that runs on commercially available hardware (PCs, Raspberry Pi series, and other single board computers) is free for anyone to build and use, including commercial use, modification, and redistribution, under the [zlib License](LICENSE). zedBSD stays under zlib as its long-term license.

Some features can only be realised on hardware designed by this project. Those features are published as source under the same license, but they depend on that hardware and do not run on a generic PC or Raspberry Pi. The product being sold is the computer, not a paid OS license.

Hardware projects:

- [Amaterrace GPU](https://github.com/awemorris/amaterrace-gpu)
- [Sukuna RISC](https://github.com/awemorris/sukuna-risc)

## Why a new stack

The first reason is licensing. A distribution assembled from the usual kernel, libc, desktop, and applications carries a large set of licenses that a project such as Debian spends its effort tracking. Here, zedBSD, the base userland, the libraries, Keiland, and the applications written for this system are all under the zlib License, so the base system has a single license. Optional third-party packages under `/usr` can still carry their own licenses.

The second reason is who can change the stack. On Linux, the kernel, libc, desktop, and applications are developed by separate organisations, so a change that spans all of those layers is slow, and sometimes impossible, to land as one piece of work. Here those layers are under unified direction, and a workload can be tuned by changing the kernel, the library, the compositor, and the application together.

Keiland implements the Wayland specification and adds extensions of its own. The specification is the interface; the compositor, its extensions, and the clients are written for this system so the display stack can evolve with the rest of the OS. That is a reimplementation, not a repackaging of an existing compositor.

The new kernel is not a wall. Keiland has been ported so the desktop also runs on Linux and FreeBSD, published under the zlib License for that purpose. The desktop server covers audio access, WiFi/LAN and Bluetooth settings, a picture and video media library, calls and SMS through Bluetooth-connected phones or modems, an on-screen keyboard, predictive conversion for IMEs, user account management, and FIDO2 security. It uses the Wayland protocol as its front-end API and Vulkan WSI (window system integration) as its backend, but it is a desktop OS server and application toolkit rather than only a compositor.

## Toward UNIX certification

zedBSD is written to conform to POSIX.1-2024 (the Institute of Electrical and Electronics Engineers portable operating system interface standard) but is not yet a certified UNIX system. Conformance will continue to improve, and UNIX certification from The Open Group is a goal. (`UNIX` is a registered trademark of The Open Group.)
