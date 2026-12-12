+++
title = "This Month in Redox - November 2026"
author = "Ribbon and Ron Williams"
date = "2026-11-30"
+++

Redox OS is a complete Unix-like general-purpose microkernel-based operating system
written in Rust. November was a very exciting month for Redox! Here's all the latest news.

## Donate to Redox

If you would like to support Redox, please consider donating or buying some merch!

- [Donate](https://www.redox-os.org/donate/)
- [Patreon](https://www.patreon.com/redox_os)
- [Merch](https://redox-os.creator-spring.com/)

## Wayland Support In Orbital!!

Special thanks to Wildan Mubarok this month! Wildan has done lots of valuable work in several different areas this month, as you will see below.

Wildan implemented initial Wayland support in Orbital using [Smithay](https://github.com/Smithay/smithay) modules, which allows Orbital and Wayland windows to run in the same display server (Orbital) with software rendering performance and input latency parity with Orbital.

At this moment only GTK3 and a few patched winit demos have been built with Wayland support.

- GTK3 Wayland demo (the space between the Orbital and GTK window decoration is due to lack of GTK window decoraton support)

<img src="/img/screenshot/orbital-wayland.jpg" class="img-responsive" alt="GTK3 Wayland demo running above Orbital windowing"/>

- winit Wayland demo

<img src="/img/screenshot/orbital-wayland2.png" class="img-responsive" alt="winit Wayland demo running above Orbital windowing"/>

## Initial OOM Handling

Wildan Mubarok implemented basic kernel-based OOM handling by killing user processes. Currently the system can recover but not cleanly, and is prone to fail if OOM is triggered more than once.

## Significant Kernel Deadlock Fixes

- The new contributor "mizuk1" fixed some deadlocks and a borrow panic when the kernel is accessing userspace memory and a page fault is triggered.
- Wildan Mubarok fixed some deadlocks in heavy I/O operation during self-hosted build setup, which may also fix many programs with intense I/O operation.

## Significant POSIX poll Performance Improvement

Wildan Mubarok improved the POSIX `poll` performance by 19x!! it was achieved by replacing multiple expensive system calls with a single system call on reused event file descriptor. Improvement in `poll` is expected to reflect in improved performance for Wayland and GLib.

The benchmark below test poll with zero timeout, measured in a non-KVM VM:

```
Before:
  Total Time:        0.0921 seconds
  Average Latency:   92085 ns per poll
  Throughput:        10860 ops/sec

After:
  Total Time:        0.0049 seconds
  Average Latency:   4918 ns per poll
  Throughput:        203337 ops/sec
```

## uutils 0.13 Update!

Wildan Mubarok updated our `uutils` version to 0.11 to 0.13, open [this](https://github.com/uutils/coreutils/releases) page to read the changelog/release notes

## Controlling Terminal Support

auronandace implemented initial support for controlling terminal handling, which allows multiple processes to have a terminal session with control functionality.

## Initial DNS Cache

Wildan Mubarok implemented a DNS cache in `relibc` to greatly reduce the website loading time in web browsers. The DNS cache lives on each software thread and is automatically enabled without additional patches in any software.

## Tor On Redox!

Niel D ported [Arti](https://gitlab.torproject.org/tpo/core/arti) (Rust implementation of Tor daemon), which tested a proxy to route the requests through the Tor network.

<img src="/img/screenshot/arti.png" class="img-responsive" alt="Arti running on Redox"/>

## Package Installation Checkpoint Commits

Wildan Mubarok implemented checkpoint commits in package installations to not abort the entire progress due to one network or storage failure, which allows the package installation retry to continue close to where it failed.

## Parallel Package Decompression Support

Wildan Mubarok implemented the support for parallel package decompression, the time was reduced by almost 5x (from 10 minutes and 18 seconds to 2 minutes and 47 seconds in a 6 CPU core non-KVM VM).

## Initial System Recovery

Wildan Mubarok implemented the support to run package manager commands (like `pkg install`) in a mounted RedoxFS partition on Linux, to allow repairing a dual-boot Redox installation from Linux by updating system package files. It can be performed without `chroot`.

## Fixed Flycast JIT

Wildan Mubarok fixed Flycast (Sega Dreamcast emulator) JIT which allows the CPU recompiler to work for maximum performance.

- Now JVM cube demo reaches around 50-60 FPS, before it was around 15 FPS
- Now Resident Evil Code Veronica reaches around 30 FPS, before it was around 15 FPS

## Mednafen Showcase

Jeremy Soller ported [Mednafen](https://mednafen.github.io/) (classic multi-system emulator) many years ago but it was never shown, Ribbon tried to showcase before but was blocked by regressions.

After some testing and research, Ribbon discovered that the default PS1 emulator keyboard controls are mixed and the X key is not working, he workarounded this with remapping and was able to reach in-game.

- Castlevania Symphony Of The Night

<img src="/img/screenshot/mednafen1.jpg" class="img-responsive" alt="Castlevania Symphony Of The Night on Mednafen"/>

- Crash Bandicoot 3

<img src="/img/screenshot/mednafen2.jpg" class="img-responsive" alt="Crash Bandicoot 3 on Mednafen"/>

## Crash Dump Support

Wildan Mubarok implemented crash dump support to ease/simplify our debugging, which doesn't need the external Chromium-based crash analyzer anymore.

The crash dump is only shown when a CPU exception (e.g. when a segmentation fault trigger the `SIGSEGV` signal) is unhandled by the application, and only supported on x86_64 and i586.

A new option `LD_DEBUG=symbols` (or `LD_DEBUG=all`) loads debug symbols into memory. Debug symbols (`.symtab`) are not loaded by default because it's not part of symbols needed for runtime (`.dynsym`) hence it will make load slightly slower.

This was designed to load `libc` symbols before the dynamic linker, so bugs in `ld.so` can also be caught (as usual, use [rust-demangler](https://cxxfilt.com/) to demangle symbols):

(The following crash examples are real bugs)

- Ion crash (with `LD_DEBUG=symbols` and Ion being only `--strip-debug`)

```
[ProcMgr] CRASH DUMP: pid=80 (/usr/bin/ion) sig=4 fault=0x0
  #0  0x0000000000499330 [/lib/libc.so.6] abort + 0x90
  #1  0x0000000000021dca [/usr/bin/ion] _RNvNtNtNtCs2ZfetlPuf8F_3std3sys3pal4unix14abort_internal + 0x9
  #2  0x0000000000021779 [/usr/bin/ion] _RNvNtCs2ZfetlPuf8F_3std7process5abort + 0x8
  #3  0x0000000000022039 [/usr/bin/ion] _RNvCsjcV3QP8sCdN_7___rustc12___rust_abort + 0x8
  #4  0x000000000001b939 [/usr/bin/ion] _RNvCsjcV3QP8sCdN_7___rustc18___rust_start_panic + 0x8
  #5  0x0000000000021789 [/usr/bin/ion] _RNvCsjcV3QP8sCdN_7___rustc10rust_panic + 0x8
  #6  0x0000000000217b4b [/usr/bin/ion] _RNvNtCs2ZfetlPuf8F_3std9panicking15panic_with_hook + 0x1d8
  #7  0x000000000021bd71 [/usr/bin/ion] _RNCNvNtCs2ZfetlPuf8F_3std9panicking13panic_handler0B5_ + 0x40
  #8  0x000000000021bd2c [/usr/bin/ion] _RNvCsjcV3QP8sCdN_7___rustc17rust_begin_unwind + 0x1b
  #9  0x0000000000017ffb [/usr/bin/ion] _RNvNtCsg64v8NJwIV0_4core9panicking9panic_fmt + 0x2a
  #10 0x000000000022689d [/usr/bin/ion] _RNvNtNtCs2ZfetlPuf8F_3std2io5stdio7__eprint + 0xfc
  #11 0x0000000000098be0 [/usr/bin/ion] _RINvMNtCsgkGuIPoNLlE_3ion6binaryNtB3_16InteractiveShell4execNCNvB2_19execute_interactive0EB5_ + 0x2cef
  #12 0x0000000000095caa [/usr/bin/ion] _RNvMNtCsgkGuIPoNLlE_3ion6binaryNtB2_16InteractiveShell19execute_interactive + 0x15d9
  #13 0x00000000000cce56 [/usr/bin/ion] _RNvCsgkGuIPoNLlE_3ion4main + 0x26f5
  #14 0x00000000000d1a00 [/usr/bin/ion] main + 0x17f
  #15 0x00000000004a00a5 [/lib/libc.so.6] relibc_start_v1 + 0x4f4
  #16 0x0000000000023501 [/usr/bin/ion] relibc_crt0 + 0x10
  #17 0x00000000000234dc [/usr/bin/ion] _start + 0x27
  #18 0x0000000000640119 [/lib/libc.so.6] + 0x398119
```

- `relibc` crash (with `LD_DEBUG=symbols`)

```
[ProcMgr] CRASH DUMP: pid=77 (/usr/bin/ls) sig=11 fault=0x29db000
  #0  0x00000000010c4e39 [/lib/libc.so.6] memcpy + 0x59
  #1  0x0000000001026b2c [/lib/libc.so.6] _RNvMs8_NtNtCsgKGMIT2hJR2_6relibc5ld_so3dsoNtB5_3DSO3new + 0x9fb
  #2  0x000000000103fea3 [/lib/libc.so.6] _RNvMs4_NtNtCsgKGMIT2hJR2_6relibc5ld_so6linkerNtB5_6Linker22load_objects_recursive + 0x632
  #3  0x00000000010406c7 [/lib/libc.so.6] _RNvMs4_NtNtCsgKGMIT2hJR2_6relibc5ld_so6linkerNtB5_6Linker22load_objects_recursive + 0xe56
  #4  0x000000000103cada [/lib/libc.so.6] _RNvMs4_NtNtCsgKGMIT2hJR2_6relibc5ld_so6linkerNtB5_6Linker11load_object.llvm.5136245801233023369 + 0x119
  #5  0x000000000103e661 [/lib/libc.so.6] _RNvMs4_NtNtCsgKGMIT2hJR2_6relibc5ld_so6linkerNtB5_6Linker12load_program + 0x30
  #6  0x00000000010d26aa [/lib/libc.so.6] relibc_ld_so_start + 0x1859
  #7  0x0000000000f2d635 [/lib/libc.so.6] _start + 0x1c
  #8  0x00000000012730e4 [/lib/libc.so.6] + 0x3980e4
```

- Same `relibc` crash without `LD_DEBUG=symbols`

```
[ProcMgr] CRASH DUMP: pid=86 (/usr/bin/ls) sig=11 fault=0x26a0000
  #0  0x00000000010c4e39 [/lib/libc.so.6] memcpy + 0x59
  #1  0x0000000001026b2c [/lib/libc.so.6] + 0x14bb2c
  #2  0x000000000103fea3 [/lib/libc.so.6] + 0x164ea3
  #3  0x00000000010406c7 [/lib/libc.so.6] + 0x1656c7
  #4  0x00000000010406c7 [/lib/libc.so.6] + 0x1656c7
  #5  0x000000000103cada [/lib/libc.so.6] + 0x161ada
  #6  0x000000000103e661 [/lib/libc.so.6] + 0x163661
  #7  0x00000000010d26aa [/lib/libc.so.6] relibc_ld_so_start + 0x1859
  #8  0x0000000000f2d635 [/lib/libc.so.6] _start + 0x1c
  #9  0x00000000012730d3 [/lib/libc.so.6] + 0x3980d3
```

## Memory Allocation Analyzer

Wildan Mubarok implemented the `/scheme/sys/memstat` resource to analyze all system and application memory allocations to ease memory leak investigation and find memory page space usage optimization opportunities, similar to `/proc/xxx/maps` resource in Linux.

The `PHYS_RSS` is determined from checking if physical pages are available on each page. Large programs like WebKit often do large allocation ahead so the `/scheme/sys/context` information don't look accurate to them. 

```
user:~$ cat /scheme/sys/memstat
PID    BASE                              VIRT_SIZE  PHYS_RSS   TYPE             SCHEME   PATH
1      0000000000001000:0000000000015000 80.0 KB    80.0 KB    Allocated        -        -
1      0000000000400000:00000000004A5000 660 KB     660 KB     Allocated        -        -
1      00000000004A5000:00000000004B3000 56.0 KB    56.0 KB    Allocated        -        -
1      00007FFFFFF00000:0000800000000000 1024 KB    80.0 KB    Allocated        -        -
2      0000000000001000:000000000021B000 2.10 MB    172 KB     Allocated        -        -
2      000000000021B000:000000000021C000 4.00 KB    4.00 KB    AllocShared      -        -
2      000000000021C000:000000000021D000 4.00 KB    4.00 KB    AllocShared      -        -
```

## Boot Improvements

- (boot) EuclidDivisionLemma fixed bootloader panic on failure to read a single chunk of data and retry where it failed instead, to avoid a waste of time when loading a Redox image from network boot with an unstable Internet connection

## Kernel Improvements

- (kernel) Joshua Abraham fixed ARM64 synchronization problems causing boot failures
- (kernel) MJ Pooladkhay fixed a panic due to wrong AVX presence assumption in some CPU families
- (kernel) Wildan Mubarok re-enabled the CPU scheduler periodic work stealing, which after some fixes it doesn't make the CPU idle too much
- (kernel) Wildan Mubarok implemented information messages on handled exceptions
- (kernel) Wildan Mubarok improved thread lock ordering correctness
- (kernel) Wildan Mubarok fixed futex response and timeout behavior
- (kernel) Wildan Mubarok fixed CPU scheduler work stealing unit test
- (kernel) Wildan Mubarok fixed CPU load reporting not being correct
- (kernel) Wildan Mubarok fixed unit test compilation
- (kernel) Wildan Mubarok created the `kernel.dev` optional package to provide the debug build without recipe configuration modification
- (kernel) Wildan Mubarok removed unnecessary unsafe Rust code from `FUTEX_WAKE` handling
- (kernel) Wildan Mubarok removed a unnecessary static memory allocation
- (kernel) Wildan Mubarok improved code readability
- (kernel) Anhad Singh fixed a bug with backup stacks and #DF/#MC exceptions, which fixed a page fault on boot with profiling
- (kernel) EuclidDivisionLemma implemented local stacks to allocate the stack to a CPU core and the same NUMA node of this CPU core, to avoid unnecessary remote accesses (ignoring hardware optimizations)
- (kernel) EuclidDivisionLemma fixed a bug where CPU affinity was providing non-existent CPU cores, which broke programs using CPU affinity to spawn threads

## Driver Improvements

- (driver) Jeremy Soller fixed some USB device stalls
- (driver) Jeremy Soller fixed the PS/2 touchpad of System76 Galago Pro, other computers may also be fixed
- (driver) Jeremy Soller improved PS/2 mouse error handling
- (driver) Wildan Mubarok fixed a silent NVMe command write
- (driver) Wildan Mubarok fixed a panic in VirtIO-GPU driver
- (driver) Richard Alves improved `usbhidd` and `xhcid` code readability by moving more code into modules

## System Improvements

- (sys) Wildan Mubarok implemented the support for scheme symlink mid-path
- (sys) Wildan Mubarok fixed the redundant scheme symlink loop bug
- (sys) Anhad Singh fixed `sudo` usage with Unix pipes
- (sys) auronandace replaced Redox's `grep` with [uutils grep](https://github.com/uutils/grep)
- (sys) auronandace replaced unmaintained dependencies and unified dependency version management in the global Cargo workspace
- (sys) auronandace fixed many Clippy warnings and enabled lints
- (sys) bjorn3 improved Unix domain socket token security
- (sys) bjorn3 did some code refactorings

## Relibc Improvements

- (libc) Jeremy Soller fixed `poll` problems due to lack of platform-specific code
- (libc) Akshit Gaur fixed a hang in `pthread_testcancel` function test
- (libc) Wildan Mubarok implemented `RTLD_NOLOAD` and `RTLD_NOW` to fix Mesa3D compiled with Clang
- (libc) Wildan Mubarok improved `sendmsg` and `recvmsg` functions performance
- (libc) Wildan Mubarok moved the dynamic linker debug logging from `stdout` to `stderr`, before it was being printed to and cluttering both
- (libc) Wildan Mubarok removed all unsafe Rust code from `netdb` and did input sanitization
- (libc) Wildan Mubarok reduced Assembly usage in `fork` code
- (libc) Wildan Mubarok fixed an overbound bug in `memcpy` read, which caused crashes
- (libc) Wildan Mubarok fixed a RSP register offset miscalculation during `fork`
- (libc) Wildan Mubarok fixed RCX register clobber in POSIX signals
- (libc) Wildan Mubarok fixed a `EBADF` in `SCM_RIGHTS`
- (libc) Wildan Mubarok fixed a crash in `utime` function due to not allowing NULL usage
- (libc) Wildan Mubarok fixed some Clippy warnings
- (libc) auronandace reduced more `as` casting usage to prevent problems in code refactorings
- (libc) auronandace did some fixes to constants
- (libc) auronandace added more code documentation

## Networking Improvements

- (net) auronandace updated `smoltcp` from version 0.13.1 to 0.14, open [this](https://github.com/smoltcp-rs/smoltcp/releases) page to read the changelog/release notes
- (net) Wildan Mubarok updated CA certificates to latest data
- (net) Benton60 improved networking sockets error handling to be more POSIX compliant

## RedoxFS Improvements

- (rfs) Wildan Mubarok fixed a RedoxFS hang in all package manager operations

## Orbital Improvements

- (orb) Niel D fixed the window diagonal resize detection area that was too small
- (orb) Wildan Mubarok reduced the time to access the cached wallpaper image

## Packaging Improvements

- (pkg) Wildan Mubarok fixed a false file conflict bug in package installation
- (pkg) Wildan Mubarok fixed symlink handling in `pkg verify` command (verify if package files are up-to-date)
- (pkg) Wildan Mubarok fixed the locally built package (build from source) update with remotely built packages (Redox package server)
- (pkg) Wildan Mubarok merged the `pkgar` repository into `pkgutils` repository to simplify development
- (pkg) Wildan Mubarok implemented the pedantic mode in package manager to not tolerate network and storage failures in package transactions, to test the system and catch bugs

## Programs

- (app) Jeremy Soller enabled dynamic linking on `cmatrix`
- (app) Wildan Mubarok enabled SLiRP in Redox's QEMU to allow networking
- (app) Wildan Mubarok ported `libjxl`
- (app) Wildan Mubarok updated FFmpeg from version 6.0.0 to 6.1.5
- (app) Wildan Mubarok updated GStreamer from version 1.24.12 to 1.28.9
- (app) Wildan Mubarok updated OpenSSL from version 3.5.3 to 3.5.9
- (app) Wildan Mubarok updated `libnettle` from version 3.9.1 to 4.0
- (app) Wildan Mubarok updated GnuTLS from version 3.7.10 to 3.8.14
- (app) Wildan Mubarok updated CPython from version 3.12.12 to 3.12.16
- (app) Wildan Mubarok updated PHP from version 8.4.17 to 8.4.27
- (app) Wildan Mubarok updated Tcl from version 8.6.13 to 9.1.0
- (app) Wildan Mubarok updated `libbrotli` from version 1.2.0 to 1.2.1
- (app) Wildan Mubarok updated nghttp2 from version 1.64 to 1.69
- (app) Wildan Mubarok updated `curl` from version 8.20 to 8.23
- (app) Wildan Mubarok migrated programs from zlib to [zlib-rs](https://github.com/trifectatechfoundation/zlib-rs)
- (app) Wildan Mubarok enabled dynamic linking in `kibi`
- (app) Wildan Mubarok fixed a WebKitGTK3 hang
- (app) Wildan Mubarok fixed `libunistring` compilation
- (app) Wildan Mubarok fixed Orbital window pop-ups in GTK port
- (app) Konstantin Shabanov updated `file` from version 5.46 to 5.48
- (app) Richard Alves migrated Redox games code to Rust 2024 edition

## Build System Improvements

- (build) Wildan Nubarok updated Cookbook to treat `recipe` and `host:recipe` as the same in self-hosted mode to fix `host:recipe`, due to cross-compilation being disabled
- (build) Wildan Mubarok reduced the setup time of self-hosted mode
- (build) Wildan Mubarok fixed the `native_bootstrap.sh` script execution on Redox

## Documentation Improvements

- (doc) Wildan Mubarok documented [how our GitLab MR pipelines work](https://doc.redox-os.org/book/contributing.html#pull-requests-pipelines)
- (doc) Ribbon created the [Important Rules and Notes](https://doc.redox-os.org/book/contributing.html#important-rules-and-notes) section in Contribution Guide to reduce problems
- (doc) Ribbon added a rule to forbid code migration to new files (modules) and code improvements in the same MR, to not hide Git diff and blame per-line
- (doc) Ribbon updated self-hosted development documentation to current state
- (doc) Ribbon separated old and recent hardware compatibility reports to better represent current Redox compatibility. Reports done before September 2024 are considered obsolete, due to significant boot fixes after the 0.9.0 release.
- (doc) Ribbon moved the `HARDWARE.md` document to the [Hardware Compatibility Reports](https://doc.redox-os.org/book/hw-reports.html) book page to unify documentation and save time
- (doc) Ribbon moved the `CONTRIBUTING.md` document to the [How To Contribute](https://doc.redox-os.org/book/contributing.html) book page to unify documentation and save time
- (doc) Andi McClure added package descriptions in all working recipes
- (doc) Cora Middleton improved the grammar of some book pages

## How To Test The Changes

To test the changes of this month download the `server` or `desktop` variants of the [daily images](https://static.redox-os.org/img/).

Use the `desktop` variant for a graphical interface. If you prefer a terminal-style interface, or if the `desktop` variant doesn't work, please try the `server` variant.

- If you want to test in a virtual machine use the "harddrive" images
- If you want to test on real hardware use the "livedisk" images

Read the following pages to learn how to use the images in a virtual machine or real hardware:

- [Running Redox in a virtual machine](https://doc.redox-os.org/book/running-vm.html)
- [Running Redox on real hardware](https://doc.redox-os.org/book/real-hardware.html)

Sometimes the daily images are outdated and you need to build Redox from source.
For instructions on how to do this, read the [Building Redox](https://doc.redox-os.org/book/podman-build.html) page.

### Programs

To test the changes on applications and libraries, see if the wanted program is available in the following lists and run the following command to install them: `sudo pkg install package-name`

- [x86-64 packages](https://static.redox-os.org/pkg/x86_64-unknown-redox/)
- [ARM64 packages](https://static.redox-os.org/pkg/aarch64-unknown-redox/)
- [RISC-V packages](https://static.redox-os.org/pkg/riscv64gc-unknown-redox/)
- [i586 packages](https://static.redox-os.org/pkg/i586-unknown-redox/)

There's also a package web interface if you want detailed package information:

- [x86-64 packages](https://static.redox-os.org/web/x86_64-unknown-redox/)
- [ARM64 packages](https://static.redox-os.org/web/aarch64-unknown-redox/)
- [RISC-V packages](https://static.redox-os.org/web/riscv64gc-unknown-redox/)
- [i586 packages](https://static.redox-os.org/web/i586-unknown-redox/)

## Join us on Matrix Chat

If you want to contribute, give feedback or just listen in to the conversation,
join us on [Matrix Chat](https://matrix.to/#/#redox-join:matrix.org).

<!--

## Discussion

Here are some links to discussion about this news post:

- [floss.social @redox]()
- [floss.social @soller]()
- [Patreon]()
- [Phoronix]()
- [Reddit /r/redox]()
- [Reddit /r/rust]()
- [X/Twitter @redox_os]()

-->

<!--

The following template is for screenshots

<img src="/img/screenshot/file-name.type" class="img-responsive" alt=""/>

-->

<!--

The following template is for hardware photos

<img src="/img/hardware/file-name.type" class="img-responsive" alt=""/>

-->

<!--

The following template is for YouTube videos

## Title

<iframe width="800" height="640" src="insert-the-video-embed-link-here" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

-->
