## Compiling the source code for the firmware

The firmware for the STC15W201S MCU is written using [SDCC](https://sdcc.sourceforge.net/). To build the firmware, first install the latest version of SDCC in your build environment. We strongly recommend building and flashing the module in a Linux environment, as the makefile and build scripts have only been tested in this setting.

After cloning [this repository](https://github.com/dilshan/24ch-usb-high-voltage-driver) into your build environment, execute the following commands from the root of the project directory to build the firmware for the STC15W201S MCU:

    cd firmware
    make

[[make.png]]

Upon successful compilation, an `elect-usb-relay-card.ihx` file will be generated in the same directory.

## Flashing the MCU

To flash the MCU, clone the [*stcgal* repository](https://github.com/grigorig/stcgal) and install it in your build environment. Detailed installation instructions can be found in the [stcgal's INSTALL.md](https://github.com/grigorig/stcgal/blob/master/doc/INSTALL.md) file.

Follow these steps to flash the firmware:

- Ensure that *JP201* (the jumper pads next to the STC15W201S MCU) is in the open position. By default, this jumper is open.

  [[jp201.jpg]]

- Connect the module to your PC using a USB to Type-C data cable.

- Make sure that [JP203](Connectors-and-jumpers) is set to external power mode and apply 5V power to the module.

- Run `lsusb` to ensure that CH340N is detected by the operating system. Use the `dmesg` command to find the path to the serial interface. The [Makefile](https://github.com/dilshan/24ch-usb-high-voltage-driver/blob/main/firmware/Makefile) assumes the module is mapped to `/dev/ttyUSB0`; if it is not, update the `FLASHDEV` variable in the [Makefile](https://github.com/dilshan/24ch-usb-high-voltage-driver/blob/main/firmware/Makefile) with the correct path.
[[ch340-lsusb.png]]

- Type `make flash` in your build environment. If everything is set up correctly, the programmer will be ready for the next power cycle of the STC15W201S MCU.
[[stcgal-wait-pwrcycle.png]]

- Short the JP201 jumper using a metal tweezers or screwdriver, and **hold it** until stcgal uploads the entire firmware to the device.
[[stcgal-full.png]]

After the upload is successful, disconnect all connections from the module and permanently short the JP201 jumper by soldering it.