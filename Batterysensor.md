# Building the Battery Sensor bootloader

Follow these steps to generate the hex file for the bootloader for the Product Health Battery Sensor

1. Ensure you have the AVR GCC toolchain installed. [[mac](https://www.obdev.at/products/crosspack/index.html)] [install from package manager for linux] [haven't tried Windows]
2. Checkout the "batterysensor" branch of this repository
3. cd into the `optiboot/bootloaders/optiboot` directory
4. To build the hex file, run `make batterysensor`

# Flashing the bootloader to a sensor

1. Follow the steps above for building the bootloader, then connect your ISP programmer to the sensor
2. run `make batterysensor_isp ISPPORT=/dev/tty.usbserial-ABC` ensuring you put in the correct serial port for your programmer