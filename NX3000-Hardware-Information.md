The NX3000 (and most probably NX mini) is built around the Fujitsu M7MU SoC, and doesn't run Linux.

# Chips on the board

- **M7MU**, labeled as follows:
  - SEC M7MU
  - **F** JAPAN
  - MB86S22A
  - 1420 Z17
  - E1
  - ARM
- 2x **[K4B2G1646Q](https://datasheet4u.com/datasheet-pdf/Samsung/K4B2G1646Q/pdf.php?id=903157)** 2Gb Q-die DDR3L SDRAM
- Atheros **AR6003** WiFi controller (backside)
- Spansion **ML02G100BHI00** 2Gbit NAND flash (backside)

# CPU details

- "M7MU" is the code name used for the picture + video processing SoC
  - it has a driver in the [Exynos 5260 Linux kernel](https://github.com/Jackeagle/kernel_samsung_exynos5260/) (Galaxy K Zoom), where the M7MU is a co-processor
  - there is very little documentation available for "M7MU"
  - M-7M is the 7th generation of the Milbeaut, according to the Fujitsu press release

- the NX3000 CPU has a sticker on it, hiding the actual label
- **MB86S22A** is the actual SoC identifier, leading to the **Milbeaut** image processor sold by Fujitsu / Socionext
  - [high-level specification](https://socionextus.com/wp-content/uploads/2016/07/socionext_flyer_M7M_v1.2_-eng-2.pdf)
  - ["Sep 2013: Fujitsu Releases New Milbeaut® Image Processor"](https://web.archive.org/web/20140627105054/http://jp.fujitsu.com/group/fsl/en/release/20130904-1.html)
- Milbeaut processors are also used in:
  - [Nikon Expeed 3 ARM](https://www.wikiwand.com/en/Expeed#/Expeed_3)

# Firmware Format

The `DATANX3000.bin` file has a 1024 byte header that matches closely the [M7MU firmware header for Samsung K Zoom](https://github.com/Jackeagle/kernel_samsung_exynos5260/blob/73938adda4e5a4dc9aa008c256ea3b340a3789d5/drivers/media/video/exynos/fimc-is/sensor/fimc-is-device-m7mu.h#L477-L493) that was luckily dumped by the Samsung Android team. Looks like the strings are off, but the relevant data fields seem to match. Use this project's [firmware header decoder](https://github.com/ge0rg/samsung-nx-hacks/blob/master/tools/m7mu.py) or write your own.

What's known so far:
* 1024 byte header includes meta-data, SDRAM and NAND initialization, some pointers
* bootloader code starts at `0x400` in the file, is most probably mapped to `0x40000400` and is uncompressed
* actual application code seems to start at `0x50000` and uses some sort of run-length-encoded compression or other weirdness that adds two bytes of unknown data every 16 bytes or somesuch.
* Given the SDRAM and NAND init structures, it is well possible that the firmware image is written to flash 1:1 and directly mapped into the M7MU's address space, where it performs initialization from.
* It's unclear whether the bootloader uncompresses the application from flash into RAM or whether the firmware is uncompressed when flashing.

Header dump of [`DATANXmini.bin` version 1.10](https://www.samsung.com/levant/support/model/EV-NXF1ZZB1HM3/#downloads):

| Field                          | Value |
|--------------------------------|-------|
| block_size                     | `0x400` (1024) |
| writer_load_size               | `0x4fc00` (326656) |
| write_code_entry               | `0x40000400` (1073742848) |
| sdram_param_size               | `0x90` (144) |
| nand_param_size                | `0xe1` (225) |
| sdram_data                     | snipped |
| nand_data                      | snipped |
| code_size                      | `0xafee12` (11529746) |
| offset_code                    | `0x50000` (327680) |
| version1                       | `b0 b1 ae b1 b0` |
| log                            | `b2 b0 b1 b5 b0 b1 b1 b6 b2 b1 b1 b9` |
| version2                       | `c7 cc d5 c1 cf c1 b2` |
| model                          | `80 80 80 80 ce d8 cd c9 ce c9 80 80 80` |
| section_info                   | snipped |
| pdr                            | "" |
| ddr                            | `00 b3 3f db 26 02 08 00 d7 31 08 29 01 80 00 7c 8c 07` |
| epcr                           | `00 00 3c db 00 00 08 30 26 00 f8 38 00 00 00 3c 0c 07` |

Header dump of `RS_M7MU.bin` from Samsung K-Zoom (this is the firmware file that the Android CPU sends to the M7MU CPU, apparently):

| Field                          | Value |
|--------------------------------|-------|
| block_size                     | `0x400` (1024) |
| writer_load_size               | `0x3fc00` (261120) |
| write_code_entry               | `0x40000400` (1073742848) |
| sdram_param_size               | `0x90` (144) |
| nand_param_size                | `0xe1` (225) |
| sdram_data                     | snipped |
| nand_data                      | snipped |
| code_size                      | `0x5dee12` (6155794) |
| offset_code                    | `0x40000` (262144) |
| version1                       | "00.01" |
| log                            | "201405289234" |
| version2                       | "D20FSHE" |
| model                          | "06DAGCM2" |
| section_info                   | snipped |
| pdr                            | " " |
| ddr                            | `00 12 3f db 17 00 08 00 17 10 08 29 00 00 00 3c ac 07` |
| epcr                           | `10 00 3c db 00 00 08 30 26 00 f8 38 00 00 00 3c 0c 07` |


# Recovery Mode

The service manual for other NX cameras outlines that shorting the two triangle-formed pads when powering up will start a firmware recovery from SD card.

Starting the NX3000 in that mode will make it appear as a USB device:

```
New USB device found, idVendor=04c5, idProduct=2003, bcdDevice= 1.00
New USB device strings: Mfr=0, Product=0, SerialNumber=0
```

This probably requires some custom special driver, as it only has a vendor-specific descriptor:
```
Bus 002 Device 041: ID 04c5:2003 Fujitsu, Ltd 
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               2.00
  bDeviceClass            0 
  bDeviceSubClass         0 
  bDeviceProtocol         0 
  bMaxPacketSize0        64
  idVendor           0x04c5 Fujitsu, Ltd
  idProduct          0x2003 
  bcdDevice            1.00
  iManufacturer           0 
  iProduct                0 
  iSerial                 0 
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength       0x0027
    bNumInterfaces          1
    bConfigurationValue     1
    iConfiguration          0 
    bmAttributes         0xc0
      Self Powered
    MaxPower              100mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           3
      bInterfaceClass       255 Vendor Specific Class
      bInterfaceSubClass    255 Vendor Specific Subclass
      bInterfaceProtocol    255 Vendor Specific Protocol
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0200  1x 512 bytes
        bInterval              10
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x02  EP 2 OUT
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0200  1x 512 bytes
        bInterval              10
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x83  EP 3 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0040  1x 64 bytes
        bInterval               8
Device Qualifier (for other device speed):
  bLength                10
  bDescriptorType         6
  bcdUSB               0.02
  bDeviceClass            0 
  bDeviceSubClass         0 
  bDeviceProtocol         0 
  bMaxPacketSize0        64
  bNumConfigurations      1
can't get debug descriptor: Resource temporarily unavailable
Device Status:     0x0001
  Self Powered
```