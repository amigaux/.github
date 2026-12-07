amigaux brings Commodore's Amiga UNIX to newer Amiga hardware: new kernels, loadable kernel modules,
drivers, firmware, install media and a package manager. Downloads, install guides and the
documentation are on [amigaux.org](https://amigaux.org).

### What do you need?

If in doubt, take [amix](https://github.com/amigaux/amix).

| You want to | Take |
|---|---|
| Install and use Amiga UNIX | The [install guide](https://amigaux.org/install/) on amigaux.org, and the media from the [amix-media releases](https://github.com/amigaux/amix-media/releases) |
| Build one package, port your own software, or just have a working GCC 14 cross compiler | [amix](https://github.com/amigaux/amix), as shown below |
| Build the whole release | [amix](https://github.com/amigaux/amix): `make dist`, explained in [docs/BUILDING.md](https://github.com/amigaux/amix/blob/master/docs/BUILDING.md) |
| Work on a cross compiler itself | [gcc14-cross-amix](https://github.com/amigaux/gcc14-cross-amix) for programs, [gcc-cross-amix](https://github.com/amigaux/gcc-cross-amix) for kernel space. You need these only for that. |
| Look up how the platform works | The [grimoire](https://amigaux.github.io/grimoire/), the developer reference |
| Work on the 68040/68060 kernel layer or one driver | Its own repository, in the table further down |

**One package, a port, or just the compiler.** You don't build a cross compiler yourself. Clone amix:
`make tools` pulls a ready build container that holds both cross toolchains and the Amix sysroot,
and `make recipes/<name>` builds one package in it. You need x86-64 Linux with docker and a full
clone (no `--depth`).

```sh
git clone https://github.com/amigaux/amix.git && cd amix
system/fetch-amix-system ../amix-system
make tools SYSTEM=../amix-system
make recipes/grep SYSTEM=../amix-system
```

The package lands in `out/userland/pkgs/`. For your own software, copy the package closest to it
as a template: see [building one package, the easy way](https://github.com/amigaux/amix/tree/master/userland/packages#building-one-package-the-easy-way).
GCC 14 is in the container as `m68k-elf-gcc`; to use it on the host,
[`toolchain/extract-g14.sh`](https://github.com/amigaux/amix/tree/master/toolchain#gcc-14-on-the-host)
copies it out.

### Reporting a problem or asking a question

Everything goes to [amigaux/amix](https://github.com/amigaux/amix). If you are not sure which part
is at fault, report it there anyway; we pass it on.

- **A bug or an install problem:** [open an issue](https://github.com/amigaux/amix/issues/new/choose).
- **A question or an idea:** start a [discussion](https://github.com/amigaux/amix/discussions).
- **A machine or card we don't cover yet:** [open a hardware support request](https://github.com/amigaux/amix/issues/new?template=hardware_support.md).
  Check the [supported hardware](https://amigaux.org/hardware/) first.

A good bug report names the machine (or emulator and version), the accelerator and its firmware
version, the disk controller, the file you installed from, what you did, what you expected and what
happened, and a capture of the console or serial output.

### Where things live

| Repository | What belongs there |
|---|---|
| [amigaux/amix](https://github.com/amigaux/amix) | The system: the module system, drivers, the package manager, the packages, the build |
| [amigaux/amix-040-060-port](https://github.com/amigaux/amix-040-060-port) | The kernel on the 68040 and 68060 |
| [amigaux/amix-gayle-ide](https://github.com/amigaux/amix-gayle-ide) | The A4000 Gayle IDE driver |
| [amigaux/amix-cdfs](https://github.com/amigaux/amix-cdfs) | The CD filesystem |
| [amigaux/amix-paula](https://github.com/amigaux/amix-paula) | Paula audio |
| [amigaux/amix-z3660rtg](https://github.com/amigaux/amix-z3660rtg) | The Z3660 graphics driver |
| [amigaux/va2000-amix](https://github.com/amigaux/va2000-amix) | The MNT VA2000 graphics card driver |
| [amigaux/xrtg-amix](https://github.com/amigaux/xrtg-amix) | Xrtg, an X11R5 server for the MNT VA2000 |
| [amigaux/gcc14-cross-amix](https://github.com/amigaux/gcc14-cross-amix) | The GCC 14 cross compiler for programs |
| [amigaux/gcc-cross-amix](https://github.com/amigaux/gcc-cross-amix) | The GCC 2.7.2.3 cross compiler for kernel space: kernels, modules, drivers |
| [amigaux/amix-media](https://github.com/amigaux/amix-media) | The release media: install CDs, boot floppies, disk images, Z3660 firmware |
| [amigaux/amix-system](https://github.com/amigaux/amix-system) | The Commodore AMIX 2.1 and 2.1c system files the amix build takes as input |
| [amigaux/amix-distfiles](https://github.com/amigaux/amix-distfiles) | Copies of the source archives the amix build fetches |
| [amigaux/grimoire](https://github.com/amigaux/grimoire) | The developer reference: how Amix works, the hardware, the boot path |
| [amigaux/amigaux.org](https://github.com/amigaux/amigaux.org) | The amigaux.org website and the package host configuration |

You don't need to know this to report something: amix is always the right place.

---

This project and its developers are not affiliated with, endorsed by, or sponsored by Amiga
Corporation. Amiga is a registered trademark of Amiga Corporation.
