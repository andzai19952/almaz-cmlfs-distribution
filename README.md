# ALMAZ CMLFS Distribution 

***
##  What is this?
This is repository of guidelines to build Almaz Linux, Arch Linux, Musl (libc library)-based, built with clang/llvm compiler infrastructure from A to Z, from scratch.
This project is a variant of [Clang-built, Musl-based LFS by dslm4515](https://github.com/dslm4515/CMLFS).

## What does this Almaz Linux consist of?

<ol>
<li>Apple's Clang/LLVM compiler </li>
<li>Musl standard C library </li>
<li>GNU userland as much as possible (GNU Ncurses, GNU coreutils etc.).</li>
<li>Pacman package manager. </li>
<li>Various DE, familiar for common user (for now KDE only) </li>
<li>Various init systems (for now, Sysvinit only) </li>
<li>X11Libre Xserver as main graphical server</li>
</ol>

## CMLFS Specification, on which Almaz Linux is based
<ul>
<li>C Runtime Library (system libc): Musl </li>
<li>Default C Compiler: clang (LLVM)</li>
<li>Default C++ compiler: clang++ (LLVM)</li>
<li>Default linker: lld (LLVM)</li>
<li>Default binary tools: (LLVM)</li>
<li>Secondary C Compiler: GCC</li>
<li>Secondary C++ compiler: GCC</li>
<li>Secondary binary tools: GNU Binutils</li>
<li>Secondary linker(s): bfd, gold</li>
<li>C++ standard library: libcxx (LLVM)</li>
<li>C++ ABI library: libcxxabi (LLVM)</li>
<li>Unwinding Library: libunwind (LLVM)</li>
<li>Init system: skarnet's S6 & S6-rc</li>
<li>Device manager: Udev </li>
<li>TLS Implementaion: LibreSSL</li>
<li>System Shell: Bash </li>
<li>System Gettext: gettext-tiny</li>
</ul>

## Almaz Linux Specification

<ul>
<li>C Runtime Library (system libc): Musl </li>
<li>Default C Compiler: clang (LLVM)</li>
<li>Default C++ compiler: clang++ (LLVM)</li>
<li>Default linker: lld (LLVM)</li>
<li>Default binary tools: (LLVM)</li>
<li>Secondary C Compiler: none</li>
<li>Secondary C++ compiler: none</li>
<li>Secondary binary tools: none</li>
<li>Secondary linker(s): none</li>
<li>C++ standard library: libcxx (LLVM)</li>
<li>C++ ABI library: libcxxabi (LLVM)</li>
<li>Unwinding Library: libunwind (LLVM)</li>
<li>Init system: Sysvinit</li>
<li>Device manager: Systemd Udev </li>
<li>TLS Implementaion: OpenSSL</li>
<li>System Shell: Bash </li>
<li>System Gettext: GNU Gettext</li>
<li>System Ncurses: GNU Ncurses</li>
<li>System DE: KDE6 on KF6 and Qt6</li>
<li>System package manager: pacman</li>
<li>System KRB5 Implementaion: heimdal</li>
</ul>

## Structure of this guideline

 - [ ] [Chapter 1 - introduction to build process] (./chapter01/chapter01.md)
 - [ ] [Chapter 2 - preparing the host system] (./chapter02/chapter02.md)
 - [ ] [Chapter 3 - packages and patches for CMLFS] (./chapter03/chapter03.md)
 - [ ] [Chapter 4 - final preparations] (./chapter04/chapter04.md)
 - [ ] [Chapter 5 - compiling of cross-toolchain (CGNUTOOLS)] (./chapter05/chapter05.md)
 - [ ] [Chapter 6 - compiling of GCC-free toolchain (LLVMTOOLS) and cross-compiling of temporary tools] (./chapter06/chapter06.md)
 - [ ] [Chapter 7 - entering chroot and building additional temporary tools] (./chapter07/chapter07.md)
 - [ ] [Chapter 8 - installing basic CMLFS system software] (./chapter08/chapter08.md)
 - [ ] [Chapter 9 - system configuration] (./chapter09/chapter09.md)
 - [ ] [Chapter 10 - making system bootable and prepare for beyond] (./chapter10/chapter10.md)
 - [ ] [Chapter 11 - Beyond the CMLFS] (./chapter11/chapter11.md)
 - [ ] [Chapter 12 - Guidelines for kernel configuration and other stuff] (./chapter12/chapter12.md)
