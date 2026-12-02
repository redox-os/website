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

Wildan Mubarok implemented initial Wayland support in Orbital using [Smithay](https://github.com/Smithay/smithay) modules, which allows Orbital and Wayland windows to run in the same display server (Orbital) and highest Wayland software rendering performance.

<img src="/img/screenshot/file-name.type" class="img-responsive" alt=""/>

<img src="/img/screenshot/file-name.type" class="img-responsive" alt=""/>

## Initial OOM Handling

Wildan Mubarok implemented kernel-based OOM handling/process killing to prevent system hangs due to OOM, but bugs are still being discovered and fixed.

## Significant Kernel Deadlock Fixes

Wildan Mubarok fixed multiple deadlocks to fix native compilation and continue self-hosting progress, which may also fix many other programs.

## Fixed Flycast JIT

Wildan Mubarok fixed Flycast JIT which allows the CPU recompiler to work.

- Now JVM cube demo reaches around 50-60 FPS, before it was around 15 FPS
- Now Resident Evil Code Veronica reaches around 30 FPS, before it was around 15 FPS

## Crash Dump Support

Wildan Mubarok implemented crash dump support to ease/simplify our debugging, which don't need the external Chromium-based crash analyzer anymore.

## Kernel Improvements

- (kernel) 

## Driver Improvements

- (driver) 

## System Improvements

- (sys) auronandace replaced Redox's `grep` with [uutils-grep](https://github.com/uutils/grep)
- (sys) auronandace replaced unmaintained dependencies and unified dependency version management in the global Cargo workspace
- (sys) auronandace fixed many code warnings and enabled Clippy lints

## Relibc Improvements

- (libc) Akshit Gaur fixed a hang in `pthread_testcancel` function test
- (libc) auronandace added a test for TIOCSCTYY ioctl

## Networking Improvements

- (net) 

## RedoxFS Improvements

- (rfs) 

## Orbital Improvements

- (orb) Niel D fixed the window diagonal resize detection area that was too small

## Packaging Improvements

- (pkg) Wildan Mubarok merged the `pkgar` repository into `pkgutils` repository to simplify development

## Programs

- (app) Wildan Mubarok migrated programs from zlib to [zlib-rs](https://github.com/trifectatechfoundation/zlib-rs)
- (app) Wildan Mubarok enabled dynamic linking in `kibi`
- (app) Wildan Mubarok fixed Orbital window pop-ups in GTK port
- (app) Richard Alves migrated Redox games code to Rust 2024 edition

## Build System Improvements

- (build) 

## Documentation Improvements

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
