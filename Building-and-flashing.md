## Compiler
`arm-none-eabi GCC version 10.3.1` is recommended, which is the current version on Ubuntu 22.04.03 LTS. Other versions may generate a flash file that is too big. You can get an appropriate version from: https://developer.arm.com/downloads/-/gnu-rm

##  Building
To build the firmware, you need to fetch the submodules and then run make:

```
git submodule update --init --recursive --depth=1
make
```

## Flashing
Use the `firmware.bin` file with either [RT-890-Flasher](https://github.com/OEFW-community/radtel-rt-890-flasher) or [RT-890-Flasher-CLI](https://github.com/OEFW-community/radtel-rt-890-flasher-cli)

For detailed instructions on how to flash, follow https://github.com/OEFW-community/radtel-rt-890-flasher?tab=readme-ov-file#flashing-the-firmware