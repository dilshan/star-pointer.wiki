## Building the firmware

Following software and hardware components are necessary to compile and flash the StarPointer firmware:

- [GNU Arm Embedded Toolchain](https://developer.arm.com/Tools%20and%20Software/GNU%20Toolchain)
- [An open-source version of the STMicroelectronics ST-LINK Tools](https://github.com/stlink-org/stlink)
- [ST-LINK/V2 USB debugger / programmer](https://www.st.com/en/development-tools/st-link-v2.html) or [clone](https://s.click.aliexpress.com/e/_A5UZOd)
- [3.3V USB to TTL serial cable/adapter](https://s.click.aliexpress.com/e/_9QJSvR)

This firmware is developed in a Linux environment, and therefore it is recommended to use a Linux-based system to build the firmware.

The complete source code of the StarPointer firmware is available on the [GitHub repository](https://github.com/dilshan/star-pointer/). Use the following commands to obtain the source code with the [_LibOpenCM3_](https://libopencm3.org) library:

```
git clone git@github.com:dilshan/star-pointer.git
cd star-pointer/
git submodule update --init --recursive
```
After cloning the source code, issue the following commands to compile the firmware:

```
cd firmware/libopencm3/
make

cd ..
make
```
After the successful compilation, the `starpointer.hex` file may need to generate in the `firmware` directory.

The compiled firmware binary is also available to download in the [release](https://github.com/dilshan/star-pointer/releases) section of this project repository.

## Flash firmware

## Monitoring the firmware logs