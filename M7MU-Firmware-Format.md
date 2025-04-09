# M7MU / Milbeaut MB86S22A (NX3000 / NX mini / K-Zoom)

## Firmware header

The `DATANX3000.bin` file has a 1024 byte header that matches closely the [M7MU firmware header for Samsung K Zoom](https://github.com/Jackeagle/kernel_samsung_exynos5260/blob/73938adda4e5a4dc9aa008c256ea3b340a3789d5/drivers/media/video/exynos/fimc-is/sensor/fimc-is-device-m7mu.h#L477-L493) that was luckily dumped by the Samsung Android team. Looks like the strings are off, but the relevant data fields seem to match. Use this project's [firmware header decoder](https://github.com/ge0rg/samsung-nx-hacks/blob/master/tools/m7mu.py) or write your own.

What's known so far:
* 1024 byte header includes meta-data, SDRAM and NAND initialization, some pointers to (file?) sections (some ASCII strings have the high bits set)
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
| version1                       | "01.10" |
| log                            | "201501162119" |
| version2                       | "GLUAOA2" |
| model                          | "NXMINI" |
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

## Section info

The `section_info` is a 25x uint32 array containing the number of sections (typically 7), followed by tuples of section number (1..7) and respective section size.

| Offset | Size | Section |
|--------|-----:|---------|
| 00000400 |    326656 | boot (implicit) |
| 00050000 |   5301868 | chunk-01 |
| 0055e800 |   1726853 | chunk-02 |
| 00704200 |        16 | chunk-03 |
| 00704400 |    400660 | chunk-04 |
| 00766200 |   4098518 | chunk-05 |
| 00b4ec00 |        16 | chunk-06 |
| 00b4ee00 |        16 | chunk-07 |
| 00b4f000 | 123152628 | SF_RESOURCE (implicit) |

The first section begins at `offset_code`, and the following sections are 512-byte aligned. In total, the sum of section sizes is approximately 3 kilobytes smaller than `code_size`, however with the alignment and padding, the sections actually need more space.

The sections are compressed using an unknown method.

## SF_RESOURCE

At the next 2KB boundary after the sections, there is a `SF_RESOURCE` filesystem. It begins with a 32 bytes header containing the magic string "SF_RESOURCE", a version number, and the number of files (e.g. N = 0xa3 = 163 files):

```
00000000: 5346 5f52 4553 4f55 5243 4500 0000 0000  SF_RESOURCE.....
00000010: 3031 2e30 a300 0000 0000 0000 0000 0000  01.0............ 
```

After that, there is a 64 byte block for each file metadata, with the filename, offset and size:

```
00000020: 4e58 4d49 4e49 2e48 4558 0000 0000 0000  NXMINI.HEX......
00000030: 0000 0000 0000 0000 0000 0000 0000 0000  ................
00000040: 0000 0000 0000 0000 0000 0000 0000 0000  ................
00000050: 0000 0000 0000 0000 0000 0000 0c92 0000  ................
00000060: 6364 2e69 736f 0000 0000 0000 0000 0000  cd.iso..........
00000070: 0000 0000 0000 0000 0000 0000 0000 0000  ................
00000080: 0000 0000 0000 0000 0000 0000 0000 0000  ................
00000090: 0000 0000 0000 0000 00c0 0000 00f8 0600  ................
...
```

The offsets are relative to the end of the header (32+N*64 bytes). Listed files:

 - NXMINI.HEX at offset=0 with size=37388
 - cd.iso at offset=49152 with size=456704 (matching an actual ISO-9660 fs in the SF_RESOURCE block at position 49152 + 32 + 163*64 = 59616)