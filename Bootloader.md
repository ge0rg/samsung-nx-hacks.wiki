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

## UART Shell

A brave user needs to disassemble the device to find the UART. Or maybe [use the right resistor combination to access it via USB](http://www.accuvant.com/blog/building-a-nexus-4-uart-debug-cable)
```
bootloader> 
Supported bult-in commands:
help
boot
show
test
usage: show [cmd]
       show help
            display this help screen.
       show env
            display environment variables.
       show image
            display image informations.
       show image_raw
            display image raw informations.
```

# dnloader (Probably the actual firmware loader tool)

It seems like PNLBL or the di-camera-app is extracting metadata from a `nx300.bin` file on SD card, and then on bootup a dnloader is launched that performs the actual firmware flashing.