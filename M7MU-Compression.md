# Section compression in M7MU firmware files

Affected models: NX mini, NX3000, NX3300, Galaxy K Zoom 

This describes how the individual `chunk-0x.bin` sections in the firmware file are compressed, and is based on the [Reverse-engineering Fujitsu M7MU RELC hardware compression](https://op-co.de/blog/posts/fujitsu_relc_compression/) blog post.

## Fujitsu RELC

The compression algorithm is a hardware-accelerated invention of Fujitsu, an optional block in their ARM SoCs. Therefore, there is no actual code in the firmware to decompress. 

## Section format

The section file consists of individual subsections, appended after each other. The first subsection has a decompressed size of 32768 bytes, all the the following ones 24576 bytes.

The end of file mark is a special `0x0000` subsection.

## Subsection format

Each subsection begins with a 16-bit big endian `header` consisting of a 1-bit compression `flag` in the MSB and a 15-bit subsection `size` value, followed by `size` bytes.

|Header  |flag|size|interpretation|
|-------:|---:|---:|--------------|
|`0x0001`-`0x7fff`|0|0-32767|`size` bytes of compressed data|
|`0x8000`|   1|   0|special case: size=32768 bytes of uncompressed data|
|`0x8001`-`0xffff`|1|0-32767|`size` bytes of uncompressed data|
|`0x0000`|   0|   0|end of section file|

## Uncompressed subsection

The next `size` bytes after the header are copied verbatim into the output. They are also added to the decompressor's lookup window.

## Compressed subsection

The next `size` bytes form a compressed stream consisting of individual LZSS `blocks`.

### LZSS blocks

Each block consists of a 16-bit big-endian `flag` bitmask, read MSB to LSB, followed by up to sixteen `literal` bytes (flag=0) or `tokens` (flag=1).

Example `flag` values:

|  flag  | flag binary         |meaning|
|--------|---------------------|-------|
|`0x0000`|`0000'0000'0000'0000`|followed by 16 literals|
|`0x8000`|`1000'0000'0000'0000`|followed by 1 token, then 15 literals|
|`0x0400`|`0000'0100'0000'0000`|followed by 5 literals, then 1 token, then 9 literals|

### LZSS literals

Literals are sequences of bytes copied 1:1 into the output stream (and into the lookup window).

### LZSS tokens

Each token is a reference into the lookup window, consisting of:

- `offset` (how many bytes to go back from the end of the window)
- `length` (number of bytes to copy from the window)

The minimum size of the token is 16 bits, encoding offset (o) and length (L) as follows: `oooo'oLLL'oooo'oooob`

For a token to be *efficient*, it needs to represent at least 3 bytes, so `encoded_length = actual_length - 3`

The maximum `encoded_length` value in three bits is 7, which is quite short. Therefore, for longer lengths, a variable-length length encoding is used 😉

Actual lengths from 10 to 264 are encoded by appending another byte to the token and adding it to the total length. Length >=265 are appending and adding another (and another, and another) byte, with no upper limit.

Example token values:

|  flag  | encoded length | offset | meaning|
|-------:|---------------:|-------:|--------|
|`0x00 0x00`|`0x0`|`0x000`|special value meaning end-of-subsection|
|`0x00 0x08`|`0x0`|`0x008`|3+0 = 3 bytes to be copied from offsets -8, -7, -6 in the lookup window|
|`0x04 0x01`|`0x4`|`0x001`|3+4 = 7 bytes to be copied from offset -1 (repeating the last byte)|
|`0x34 0xbc`|`0x4`|`0x6bc`|3+4 = 7 bytes to be copied from offset -1724 (`1724 = 0x6bc`)|
|`0x07 0x88 0x00`|`0x7+0x00`|`0x088`|3+7+0 = 10 bytes to be copied from offset -136 (`136 =  0x88`)|
|`0x07 0x88 0x01`|`0x7+0x01`|`0x088`|3+7+1 = 11 bytes to be copied from offset -136 (`136 =  0x88`)|
|`0x17 0x00 0xfe`|`0x7+0xfe`|`0x200`|3+7+254 = 264 bytes to be copied from offset -512 (`512 =  0x200`)|
|`0x17 0x00 0xff 0x00`|`0x7+0xff+0x00`|`0x200`|3+7+255+0 = 265 bytes to be copied from offset -512 (`512 =  0x200`)|

Two example decoded blocks (taken from offset `0x003d1b18` in `chunk-05.bin` in NX mini firmware 1.10):

| input bytes | meaning | output bytes |
|-------------|---------|---------------|
|`00 00`      |flag byte: 16 literals||
|`616e 6420 636f 6e74 7269 6275 746f 7273`|16 literals|`616e 6420 636f 6e74 7269 6275 746f 7273` ("and contributors")|
|`00 02`      | flag byte: 14 literals, 1 token, 1 literal||
|`0054 6869 7320 7072 6f67 7261 6d20`|14 literals|`0054 6869 7320 7072 6f67 7261 6d20` ("\0 This program ")|
|`00 0b`      |token: 3 bytes at offset -0xb=-11|`69 7320` ("is ")|
|`66`         |1 literal|`66` ("f")|

## Compression window

The lookup window is limited to 13-bit offsets, thus 8192 bytes. At the beginning of the decompression it is empty, there are no lookups beyond the beginning of the window. It is extended with each uncompressed byte written to the output stream.