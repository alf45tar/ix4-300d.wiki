Leds are not working with mainline Debian kernel because the `armhf` kernel is not compiled with
```
CONFIG_GPIO_74X164=m
```

The easiest way to build a custom kernel (the kernel with the configuration different from the one used in the official packages) from the Debian kernel source is to use the `linux-source` package and the `make bindeb-pkg` target.

The following commands must be executed on `ix4-300d` in a folder (for example `/srv` works for me) with at least 20 GB of available space.

1. First, prepare the kernel tree.
   ```
   apt install linux-source
   tar -xf /usr/src/linux-source-6.1.tar.xz
   cd linux-source-6.1
   ```

2. Generate a configuration based on the running kernel and the currently loaded modules
   ```
   make localmodconfig
   ```

3. Use the console-based menu configuration by invoking the command
   ```
   apt install libncurses-dev
   make nconfig
   ```

   Linux Kernel Configuration─>Device Drivers─>GPIO Support─>SPI GPIO expanders─>74x164 serial-in/parallel-out 8-bits shift register

   After the configuration process is finished, the new or updated kernel configuration will be stored in `.config` file in the top-level directory. 

4. The build is started using the commands
   ```
   make clean
   make bindeb-pkg
   ```
   As a result of the build, a custom kernel package `linux-image-6.1.90-1_armhf-lpae.deb` (name will reflect the version of the kernel and build number) will be created in the directory one level above the top of the tree.

5. It may be installed using `dpkg` just as any other package:
   ```
   dpkg -i ../linux-image-6.1.90-1_armhf-lpae.deb
   ```
   This command will unpack the kernel, generate the initrd if necessary, and configure the bootloader to make the newly installed kernel the default one.

6. Prepare the files for U-Boot bootloader
   ```
   cd /boot
   cat vmlinuz dtb > vmlinuz_ix4_300d
   mkimage -A arm -O linux -T kernel  -C none -a 0x04000000 -e 0x04000000 -n "Linux Customized" -d vmlinuz_ix4_300d uImage
   mkimage -A arm -O linux -T ramdisk -C none -a 0x2000000  -e 0x2000000  -n "Linux Customized" -d initrd.img       uInitrd
   ```

7. If this command completed without any problems, you can reboot using the
   ```
   reboot
   ```
   command to boot the new kernel.

7. After reboot leds are availbale under `/sys/class/leds`.