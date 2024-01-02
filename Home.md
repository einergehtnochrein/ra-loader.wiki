# Loader for Ra Radiosonde Receiver

The (secondary) bootloader occupies the first 32 KiB sector of the flash.

  * It checks the CRC of the loader firmware, and launches the firmware if the calculated CRC matches the CRC stored in the image.
  * In case of a missing firmware image or a mismatch of the CRC, the loader enters firmware download mode and accepts a firmware download via BLE.
  * If necessary (for instance in case of a valid but buggy firmware image), the loader can be forced into firmware download mode by pulling port P0.22 low during power up.
  * For maintenance purpose only, the loader offers a bridge mode between the BL652 Bluetooth module UART and a virtual serial port on the USB interface. Tools from the module manufacturer Laird Connectivity can then be used to update the BL652 firmware. The bridge mode is entered when port P0.4 is pulled low during power up.
  * In firmware download mode a virtual serial port is available on the USB interface. Commands are available to modify the configuration of the firmware (BL52 baudrate, BLE link parameters, etc).

**NOTE**: The product string descriptor of the USB interface differs between firmware download mode and BL652 bridge mode. It is "`Ra2 Configurator`" and "`Ra2 BL652 Bridge`" respectively.

# Loader Images

  * V4 (obsolete). [HEX file](files/ra2_loader_4.hex)
  * V7 (current). Built with gcc-arm-none-eabi version 2020q2. [HEX file](files/ra2_loader_7.hex)
