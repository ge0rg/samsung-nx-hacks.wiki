# Section compression in M7MU firmware files

Affected models: NX mini, NX3000, NX3300, Galaxy K Zoom 

This describes how the individual `chunk-0x.bin` sections in the firmware file are compressed.

## Fujitsu RELC

The compression algorithm is a hardware-accelerated invention of Fujitsu, an optional block in their ARM SoCs. Therefore, there is no actual code in the firmware to decompress. 

## Section format

The section file consists of individual subsections, appended after each other. The first subsection has a decompressed size of 32768 bytes, all the the following ones 24576 bytes.

The end of file mark is a special `0x0000` subsection.

## Subsection format

Each subsection begins with a 1-bit compression `flag` and a 15-bit big endian subsection `size` value, followed by `size` bytes.

header|flag|size|interpretation


## ⚠️ WORK IN PROGRESS ⚠️

The compression seems to be a variant of LZSS, similar to [HP printer firmware](https://web.archive.org/web/20201027065356/https://www.jsof-tech.com/unpacking-hp-firmware-updates-part-3/).

## LZSS Analysis (flags, tokens, literals)

Based on [NX mini firmware](https://nxfiles.nx.tc/files/NXmini/Firmware/) 1.10, extracted with [m7mu.py](https://github.com/ge0rg/samsung-nx-hacks/blob/master/tools/m7mu.py), chunk-05.bin contains a compressed form of the rather long [wpa_supplicant license string](https://w1.fi/cgit/hostap/tree/wpa_supplicant/wpa_supplicant.c?id=9e0749737c39312da005391c13eb715b2e5d5b1c#n52), giving a good opportunity for known plaintext matching:

```c
"wpa_supplicant v" VERSION_STR="0.8.x" "\n"
"Copyright (c) 2003-2011, Jouni Malinen <j@w1.fi> and contributors"

"This program is free software. You can distribute it and/or modify it\n"
"under the terms of the GNU General Public License version 2.\n"
"\n"
"Alternatively, this software may be distributed under the terms of the\n"
"BSD license. See README and COPYING for more details.\n"
```

Hex dump from the compressed file, offset 0x003d1acc:
```
003d1ab0: 4749 4e00 6172 4852 334b 5933 0000 2066  GIN.arHR3KY3.. f
003d1ac0: 6f72 2054 6872 6561 6458 0077 7061 0200  or ThreadX.wpa..
003d1ad0: 5f73 7570 706c 48b2 6e74 2076 302e 382e  _supplH.nt v0.8.
003d1ae0: 7800 000a 436f 7079 7269 6768 7420 2863  x...Copyright (c
003d1af0: 2920 3280 0000 352d 3230 3131 2c20 4a6f  ) 2...5-2011, Jo
003d1b00: 756e 6920 4d61 0000 6c69 6e65 6e20 3c6a  uni Ma..linen <j
003d1b10: 4077 312e 6669 3e20 0000 616e 6420 636f  @w1.fi> ..and co
003d1b20: 6e74 7269 6275 746f 7273 0002 0054 6869  ntributors...Thi
003d1b30: 7320 7072 6f67 7261 6d20 000b 6600 0072  s program ..f..r
003d1b40: 6565 2073 6f66 7477 6172 652e 2059 6f21  ee software. Yo!
003d1b50: 0a75 2000 7120 6469 7303 3465 2069 7401  .u .q dis.4e it.
003d1b60: 462f 009c 6d04 006f 6469 6679 0011 0a75  F/..m..odify...u
003d1b70: 6e64 6572 2074 6865 4100 2050 2b6d 7320  nder theA. P+ms
003d1b80: 6f66 020d 474e 5520 4765 6e65 0100 7261  of..GNU Gene..ra
003d1b90: 6c20 5075 6200 bc20 4c69 6365 6e73 6504  l Pub.. License.
003d1ba0: 0520 7665 7273 5079 2032 2e0a 0a41 6c00  . versPy 2...Al.
003d1bb0: 366e 5089 0701 7665 6c79 2c00 3a00 8805  6nP...vely,.:...
003d1bc0: 8320 6d61 7920 6265 0781 0120 4664 2007  . may be... Fd .
003d1bd0: 6e0c 0a42 5344 206c 035f 2e20 5300 c730  n..BSD l._. S..0
003d1be0: fb44 2190 4d45 02f4 434f 5059 3013 0a53  .D!.ME..COPY0..S
003d1bf0: 6d6f 0057 6465 7461 044b 696c 732e 0a0f  mo.Wdeta.Kils...
... 
```

Assuming that the plaintext bytes in the compressed block are literals and the other bytes are control bytes, we can do a first attempt at matching and understanding the control bytes as follows starting at offset 0x3d1abc ("literal N" means the compressed block contains N bytes matching the known plaintext, "insert N" means there are no literals matching the respective known plaintext, and we need to insert N bytes from somewhere):

```
00 00 literal 16 " for ThreadX\0wpa"

02 00 = 0000.0010.0000.0000b
literal 6 "_suppl" 
48 b2 insert 3 "ica" (location yet unknown) 
literal 9 "nt v0.8.x"

00 00 literal 16 "\nCopyright (c) 2"

80 00 = 1000.0000.0000.0000b
00 35 insert 3 "003"
literal 15 "-2011, Jouni Ma"

00 00 literal 16 "linen <j@w1.fi> "
00 00 literal 16 "and contributors"

00 02 = 0000.0000.0000.0010b
literal 14 "\0 This program "
00 0b  insert 3 "is " (-11)
literal 1 "f"
```

LZSS is beginning each block with a **flag** bitmask, defining the number and order of the following **literals** and **tokens**. In the chunk, `00 00` is often followed by 16 literal bytes, so we assume the flag is 16 bits where 0 stands for "literal" and 1 stands for "token".

The second flag, `0000.0010.0000.0000b` is followed by six literal bytes, the two yet unknown bytes `48 b2` and nine literal bytes, so the flag must start with the MSB and work the bits down. The token has two bytes and is supposed to add "ica" to the decompressed stream.

A token must make the compressed stream shorter, so it needs to represent at least three bytes to be worth it. LZSS is thus usually subtracting 3 from the encoded length value.

The last chunk is a good example for how the token encoding works:

```
00 02 = 0000.0000.0000.0010b
literal 14 "\0 This program "
00 0b  insert 3 "is " (-11)
literal 1 "f"
```

The token needs to encode the string "is ", and such a string is located in the previous literal, 11 bytes before the current position. So we can say that the encoded length is 3-3=0x00 and the encoded offset is 11=0x0c, matching the token.

Later examples confirm that the length is stored in the lower bits of the first token byte.

What we don't know yet is how many bits are reserved respectively, and if there are any other flags stored in the token. 

The token value `48 b2` with an encoded length of 0 implies that only three bits of the first byte are used for the length.

## Broken Decoder Version 1 (variable length tokens!)

There is a preliminary [m7mu-decompress.py](https://gist.github.com/ge0rg/1bb08322682a6ed995860dabeea03e22) tool available that can dump the control structure and attempt at decompressing. It doesn't fully work, this is depressing.

The following will decode 14 blocks from the above compressed stream (ignore the inserted 0x00s due to not having a properly populated window), until "may be distribut", and then break apart:

```
$ m7mu-decompress.py -d -O $((0x003d1abc)) chunk-05.bin -o chunk-05.raw -C15
003d1abc: bitmask 0x0000=0000'0000'0000'0000b
    literal b' for ThreadX\x00wpa'
003d1ace: bitmask 0x0200=0000'0010'0000'0000b
    literal b'_suppl'
    token   0x48b2=0100'1000'1011'0010b: 3 at -2482
        --> b'\x00\x00\x00'
    literal b'nt v0.8.x'
003d1ae1: bitmask 0x0000=0000'0000'0000'0000b
    literal b'\nCopyright (c) 2'
003d1af3: bitmask 0x8000=1000'0000'0000'0000b
    token   0x0035=0000'0000'0011'0101b: 3 at -53
        --> b'\x00\x00\x00'
    literal b'-2011, Jouni Ma'
003d1b06: bitmask 0x0000=0000'0000'0000'0000b
    literal b'linen <j@w1.fi> '
003d1b18: bitmask 0x0000=0000'0000'0000'0000b
    literal b'and contributors'
003d1b2a: bitmask 0x0002=0000'0000'0000'0010b
    literal b'\x00This program '
    token   0x000b=0000'0000'0000'1011b: 3 at -11
        --> b'is '
    literal b'f'
003d1b3d: bitmask 0x0000=0000'0000'0000'0000b
    literal b'ree software. Yo'
003d1b4f: bitmask 0x210a=0010'0001'0000'1010b
    literal b'u '
    token   0x0071=0000'0000'0111'0001b: 3 at -113
        --> b'\x00\x00n'
    literal b' dis'
    token   0x0334=0000'0011'0011'0100b: 6 at -52
        --> b'tribut'
    literal b'e it'
    token   0x0146=0000'0001'0100'0110b: 4 at -70
        --> b' and'
    literal b'/'
    token   0x009c=0000'0000'1001'1100b: 3 at -156
        --> b'or '
    literal b'm'
003d1b65: bitmask 0x0400=0000'0100'0000'0000b
    literal b'odify'
    token   0x0011=0000'0000'0001'0001b: 3 at -17
        --> b' it'
    literal b'\nunder the'
003d1b78: bitmask 0x4100=0100'0001'0000'0000b
    literal b' '
    token   0x502b=0101'0000'0010'1011b: 3 at -2603
        --> b'\x00\x00\x00'
    literal b'ms of'
    token   0x020d=0000'0010'0000'1101b: 5 at -13
        --> b' the '
    literal b'GNU Gene'
003d1b8c: bitmask 0x0100=0000'0001'0000'0000b
    literal b'ral Pub'
    token   0x00bc=0000'0000'1011'1100b: 3 at -188
        --> b'l\x00\x00'
    literal b' License'
003d1b9f: bitmask 0x0405=0000'0100'0000'0101b
    literal b' vers'
    token   0x5079=0101'0000'0111'1001b: 3 at -2681
        --> b'\x00\x00\x00'
    literal b' 2.\n\nAl'
    token   0x0036=0000'0000'0011'0110b: 3 at -54
        --> b'\x00\x00\x00'
    literal b'n'
    token   0x5089=0101'0000'1000'1001b: 3 at -2697
        --> b'\x00\x00\x00'
003d1bb4: bitmask 0x0701=0000'0111'0000'0001b
    literal b'vely,'
    token   0x003a=0000'0000'0011'1010b: 3 at -58
        --> b' th'
    token   0x0088=0000'0000'1000'1000b: 3 at -136
        --> b'is '
    token   0x0583=0000'0101'1000'0011b: 8 at -131
        --> b'software'
    literal b' may be'
    token   0x0781=0000'0111'1000'0001b: 10 at -129
        --> b' distribut'
003d1bca: bitmask 0x0120=0000'0001'0010'0000b
    literal b'Fd \x07n\x0c\n' 🤯🤬 the F is incorrect
    token   0x4253=0100'0010'0101'0011b: 5 at -2131
        --> b'\x00\x00\x00\x00\x00'
    literal b'D '
    token   0x6c03=0110'1100'0000'0011b: 7 at -3331
        --> b'\x00\x00\x00\x00\x00\x00\x00'
    literal b'_. S\x00'
```

```
$ xxd chunk-05.raw
00000000: 2066 6f72 2054 6872 6561 6458 0077 7061   for ThreadX.wpa
00000010: 5f73 7570 706c 0000 006e 7420 7630 2e38  _suppl...nt v0.8
00000020: 2e78 0a43 6f70 7972 6967 6874 2028 6329  .x.Copyright (c)
00000030: 2032 0000 002d 3230 3131 2c20 4a6f 756e   2...-2011, Joun
00000040: 6920 4d61 6c69 6e65 6e20 3c6a 4077 312e  i Malinen <j@w1.
00000050: 6669 3e20 616e 6420 636f 6e74 7269 6275  fi> and contribu
00000060: 746f 7273 0054 6869 7320 7072 6f67 7261  tors.This progra
00000070: 6d20 6973 2066 7265 6520 736f 6674 7761  m is free softwa
00000080: 7265 2e20 596f 7520 0000 6e20 6469 7374  re. You ..n dist
00000090: 7269 6275 7465 2069 7420 616e 642f 6f72  ribute it and/or
000000a0: 206d 6f64 6966 7920 6974 0a75 6e64 6572   modify it.under
000000b0: 2074 6865 2000 0000 6d73 206f 6620 7468   the ...ms of th
000000c0: 6520 474e 5520 4765 6e65 7261 6c20 5075  e GNU General Pu
000000d0: 626c 0000 204c 6963 656e 7365 2076 6572  bl.. License ver
000000e0: 7300 0000 2032 2e0a 0a41 6c00 0000 6e00  s... 2...Al...n.
000000f0: 0000 7665 6c79 2c20 7468 6973 2073 6f66  ..vely, this sof
00000100: 7477 6172 6520 6d61 7920 6265 2064 6973  tware may be dis
00000110: 7472 6962 7574 4664 2007 6e0c 0a00 0000  tributFd .n.....
00000120: 0000 4420 0000 0000 0000 005f 2e20 5300  ..D ......._. S.
```

If we look into the window at the respective offset, the string there is "distribute it", so we could actually copy not just 10 but 11 bytes from the window to the output stream. The byte after the token, which we thought is the beginning of the next flag, is `0x01`. What if this byte is actually an extension of the length field? Let's try it!

```
003d1bb4: bitmask 0x0701=0000'0111'0000'0001b
    literal b'vely,'
    token   0x003a=0000'0000'0011'1010b: 3 at -58
        --> b' th'
    token   0x0088=0000'0000'1000'1000b: 3 at -136
        --> b'is '
    token   0x0583=0000'0101'1000'0011b: 8 at -131
        --> b'software'
    literal b' may be'
    token   0x078101=0000'0111'1000'0001'0000'0001b: 11 at -129
        --> b' distribute'
003d1bcb: bitmask 0x2046=0010'0000'0100'0110b
    literal b'd '
    token   0x076e0c=0000'0111'0110'1110'0000'1100b: 22 at -110
        --> b'under the \x00\x00\x00ms of the'
    literal b'\nBSD l'
    token   0x035f=0000'0011'0101'1111b: 6 at -95
        --> b'icense'
    literal b'. S'
    token   0x00c7=0000'0000'1100'0111b: 3 at -199
        --> b'ee '
    token   0x30fb=0011'0000'1111'1011b: 3 at -1787
        --> b'\x00\x00\x00'
    literal b'D'
```
Wow, that checks out! So if the token length part is 0x07, then the third byte is also part of the token, and the value is added to the length.

Now it's not clear if 265 is the maximum lookup length or if it can be extended even more (you need 13 bits to allow a full-window lookup), and what semantics are applied. It doesn't make much sense to keep adding 0xff bytes until you've reached the maximum, after all.