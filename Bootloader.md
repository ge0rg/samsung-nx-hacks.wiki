# Samsung NX Bootloader

There are two bootloader stages before the actual OS, according to `TIZEN/project/NX300/packages/bootloader/rom.txt`:

1. D4_IPL, 8KB at offset `0x00000000`
2. D4_PNLBL, 64KB at memory offset `0x70200000`
3. OS image at memory offset 0xC0007FC0

This wiki page aims to document their tasks.

IPL and PNLBL binaries are built from the same source code directory, using `CONFIG_IPL` and `CONFIG_PNLBL` defines to distinguish functionality. Furthermore, the Makefile references a third loader, `dnloader`, that needs investigation. It is probably a "downloader" for the firmware image located on the SD card.

# D4_IPL, Initial Program Load 

Source code review pending.

According to `strings D4_IPL.bin` it performs the following tasks:

 * boot mode detection (warm start)?
 * watchdog init
 * DDR memory initialization
 * PNLBL loading

The bootloader outputs a short hello and the board version over UART.

# D4_PNLBL, Nand Bootloader ( Second Stage Loader )

Tasks:

 * Flash new firmware updates (`nx300.bin` on SD card)
 * Usage of `fwinfo` and `rom.txt` files on SD card with flashing instructions
 * Interactive shell over UART
 * ...