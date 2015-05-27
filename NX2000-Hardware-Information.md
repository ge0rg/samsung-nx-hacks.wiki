# NX2000 Hardware Data #

## CPU ##
DRIMe IV -- ARMv7 processor w/ NEON support (see [ostkind's CPU dump](https://op-co.de/blog/posts/rooting_the_nx300/#comment-3476567f386e5ee0d5116e14ad28f6e0))

## RAM ##
`Memory: 512MB = 512MB total`  
`Memory: 94184k/94184k available, 430104k reserved, 0K highmem`  
`Virtual kernel memory layout:`  
    `vector  : 0xffff0000 - 0xffff1000   (   4 kB)`  
    `fixmap  : 0xfff00000 - 0xfffe0000   ( 896 kB)`  
    `vmalloc : 0xe0800000 - 0xff000000   ( 488 MB)`  
    `lowmem  : 0xc0000000 - 0xe0000000   ( 512 MB)`  
    `modules : 0xbf000000 - 0xc0000000   (  16 MB)`  
      `.text : 0xc0008000 - 0xc06344e4   (6322 kB)`  
      `.init : 0xc0635000 - 0xc0650488   ( 110 kB)`  
      `.data : 0xc0652000 - 0xc0698660   ( 282 kB)`  
       `.bss : 0xc0698684 - 0xc06c85ec   ( 192 kB)`  
`SLUB: Genslabs=11, HWalign=64, Order=0-3, MinObjects=0, CPUs=1, Nodes=1`  

## Storage ##
Internal storage is provided by a [Micron MT29F4G08ABADAH4 4 GB NAND chip](http://www.micron.com/parts/nand-flash/mass-storage/mt29f4g08abadah4). The filesystem appears to be UBI.  
There are 11 partitions on the device. Partition map follows:  
`11 cmdlinepart partitions found on MTD device drime4-nand`  
`Creating 11 MTD partitions on "drime4-nand":`  
`0x000000000000-0x000000020000 : "ipl"`  
`0x000000020000-0x000000040000 : "pnlbl"`  
`0x000000040000-0x000000060000 : "reserved0"`  
`0x000000060000-0x000000a60000 : "kernel"`  
`0x000000a60000-0x000019a60000 : "platform_img"`  
`0x000019a60000-0x00001ae60000 : "reserved1"`  
`0x00001ae60000-0x00001b360000 : "rw_volume"`  
`0x00001b360000-0x00001bd60000 : "adj_volume"`  
`0x00001bd60000-0x00001bd80000 : "reserved2"`  
`0x00001bd80000-0x00001e580000 : "snapshot_img"`  
`0x00001e580000-0x000020000000 : "reserved3"`  

External storage is provided by a Micro-SD slot run by a Synopsys Designware MMC controller, model unknown.

## Input ##
Hardware buttons appear to be run by the DRIMe processor directly.  
Touchscreen appears to be of Melfas make. Model number unknown.

Both are available as standard Linux inputs.

## Audio ##
Analog audio codec is a [Cirrus WM8994](http://www.cirrus.com/en/products/wm8994.html?prodKey=WM8994). HDMI audio seems to be run by the DRIMe processor. Both are accessible via ALSA.

## Sensor ##
The sensor is run by the DRIMe processor using i2c. There appears to be a v4l (or v4l2) interface for it.

## Wireless ##
The wireless is an [Atheros AR6003 802.11a/b/g/n wireless chip](https://wikidevi.com/files/Atheros/specsheets/AR6003.pdf), run over SDIO.

## Other Hardware ##
* AMBA PL011 UART (serial console?)
* PL330 DMAC-267056 (looks like a DMA Controller)
* [TI TSU6111A USB charger/data switch?](http://www.ti.com/product/TSU6111A/description)
* [Ricoh R2051K02 real-time clock](http://elcodis.com/parts/6284753/R2051K02.html)