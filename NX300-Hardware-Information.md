*Part names/numbers obtained from [some](http://photo-parts.com.ua/parts/imgbrowse.php?folder=IMG_STORE/Samsung%20NX300%20PCB) [pictures](https://de.ifixit.com/Guide/Samsung+NX300+Motherboard+Replacement/36344?lang=en) of the PCB.*

## CPU ##

DRIMe IV -- ARMv7 processor w/ NEON support: `N6BDXMMB`

## RAM ##

512MB

## Storage ##

4GBit?

## Battery ##

The NX300 has a [8.58Wh Li-Ion battery](http://www.samsung.com/uk/consumer/cameras-and-camcorders/accessories/nx-camera-accessories/ED-BP1130).

The battery level can be obtained from `/sys/class/power_supply/battery/capacity`, the maximum value seems to be around `1670`.

## Other Hardware ##

 * F4216U audio/video controller
 * P21F (or P21E?): [possibly NFC?](https://fccid.io/KCC-CMM-E2K-P21F001)
 * Wolfson WM8994E audio codec
 * [Maxim MAX8682](https://www.maximintegrated.com/en/products/power/switching-regulators/MAX8682.html) 6-channel power converter
 * [TI TSU6111A USB charger/data switch?](http://www.ti.com/lit/ds/symlink/tsu6111a.pdf)