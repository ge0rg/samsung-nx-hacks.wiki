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