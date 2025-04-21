# NX Camera Wiki

Collection of resources, reverse-engineering knowledge and links related to all Samsung NX models and possible modifications.

## Hardware Information

* [[NX300 Hardware Information]] - DRIMeIV
* [[NX2000 Hardware Information]] - DRIMeIV
* [[NX3000 Hardware Information]] - M7MU
* *TBD more specs*

See also: [Samsung NX Camera Archaeology](https://op-co.de/blog/posts/samsung_nx_archaeology/)

## Firmware Format

* [[SLP Firmware Format]] - used by all Linux-based cameras from NX300 to NX1
* [[M7MU Firmware Format]] - used by NX3000 and NX mini, contains sections with custom LZSS-based [[M7MU Compression]] 
* [[SF_RESOURCE]] - resource filesystem used by NX3000 and NX mini and some WBxxxF models

## NX300 Reverse Engineering

* [[NX300 Bootloader]] - Start the OS, perform firmware updates
* [[NX300 KeyBindings]] - Linux driver, key mapping, injection
* [[Samsung's Browser|WebBrowser]] - The browser used to access/login into online services.
* [[NX300M autoexec.sh]] - downgrade to 1.10 required

## WiFi Services

* **[[WiFi Feature Matrix]] - which camera supports which services?**
* [[Email service]] - sending mails from the camera through (now dead) Samsung HTTP APIs
* [[PC Auto Backup]] - automatic sync/upload of images from the camera (SOAP, UPnP)
* [[Remote Viewfinder]] - get a live image from the camera (SOAP, HTTP stream), also [[What's known about livestream on NX camera]]
* [[Social Media]] - image upload to different social networs through (now dead) Samsung HTTP APIs

Existing Hacks:
TBD: move list from readme.
