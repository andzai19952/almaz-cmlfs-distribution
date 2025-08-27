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

## Targets of this project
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
