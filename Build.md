0. Install the toolchain

Install whatever provides arm-linux-gnueabi-* in your Linux distribution. I had troubles building 4.2 kernels with recent toolchains (GCC 9.2.0).

1. Copy configuration file

```
cp config .config
```

2. Kernel configuration

```
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- nconfig
```

3. Build!

```
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- -j8
mkimage -A arm -O linux -T kernel -C none -a 0x00008000 -e 0x00008000 -n Linux -d arch/arm/boot/zImage uImage
```