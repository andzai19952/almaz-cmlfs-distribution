Unpack linux kernel tarball:
```
tar xvf linux-$version.tar.xz
```

Begin configuration with default kernel configuration for your architecture:
```
make $arch_defconfig
```

For x86_64, this command will be:
```
make x86-64_defconfig
```

For continuation of configuring of linux kernel, type:
```
make menuconfig # for ncurses menu, or
make xconfig # for gtk config menu, or
make qconfig # for qt config menu
```
