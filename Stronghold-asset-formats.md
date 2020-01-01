# File formats
The following descriptions assume little-endian is used.

## Tgx
#### File outline:
* Header (8 bytes)
* Compressed pixel data

```cpp
struct TgxHeader {
    uint32_t width;
    uint32_t height;
};
```

#### Pixel format:
Single uint16 (big-endian). First bit is unknown (alpha?), 5 bits red, 5 bits green, 5 bits blue. 

#### Pixel data:
Consists of 1-byte command tokens. The last 5 bits are used to store the `length` of the following
pixel stream (add one).
The first 3 bits form the command. Valid commands are:
* 0x00: Raw pixel data, `length` number of pixels follow.
* 0x01: Transparent pixels, skip `length` number of pixels (no bytes following)
* 0x02: Repeating pixel, read one pixel and add `length` times to the image
* 0x04: Line break, increase y and reset x position (no bytes following)

## Gm1
#### File outline:
* Header (88 bytes)
* Color palette (5120 bytes)
* Image offsets (4 bytes each)
* Image sizes (4 bytes each)
* Image headers (16 bytes each)
* Image entries

```cpp
struct Gm1Header {
    uint32_t u0[3];
    uint32_t numberOfEntries;
    uint32_t u1;
    uint32_t dataType;
    uint32_t u2[14];
    uint32_t length;
    uint32_t u3;
};
```

#### Entry types:
1. 0x01: Interface element (Tgx compressed)
2. 0x02: Animation (Each entry is one frame)
3. 0x03: Tileset (Each entry consist of one image and one tile)
4. 0x04: Font (Tgx compressed)
5. 0x05: Uncompressed image
6. 0x06: Compressed image
7. 0x07: Like 0x05

#### Color palette:
Divided into 10 sections(unit colors), 256 colors of 2 bytes each.

#### Image offsets and sizes
Stores a uint32 for each entry in the file (number denoted in header).

#### Image headers:
Stores one header for each of the following images.
```cpp
struct ImageHeader {
    uint16_t width;
    uint16_t height;
    uint16_t offsetX;
    uint16_t offsetY;
    uint8_t partID;
    uint8_t numParts;
    uint16_t tileOffsetY;
};
```

#### Image entries:
Depends on the stored entry type.
1. For 0x01, 0x04, 0x06: One Tgx compressed image, see info above.
2. For 0x02: One Tgx compressed frame, but uses an index into the palette instead
of pixels. For multi-colored units, find color like this:
`pixel = (uint16*)palette[unit_color * 256 + index];`
3. For 0x03: One tile image plus one normal Tgx image for the building part

#### Tile image:
Placed under each image part. Consist of 16 lines of varying width. The individual widths are:
`2, 6, 10, 14, 18, 22, 26, 30, 30, 26, 22, 18, 14, 10, 6, 2`.
Calculate the xy position of each pixel like this (placed in a 30x16 image):

`x = 15 - line_width_lut[current_line] / 2 + current_pixel_in_line; y = current_line;`

## Mlb
Stores scenario descriptions.
#### File structure:
* Number of entries (1 byte)
* Section header (18 bytes)
* Text string (UTF-16LE)
* Goto 2

```cpp
struct SectionHeader {
    uint32_t u0;
    uint32_t u1;
    uint32_t u2;
    uint32_t u3;
    uint32_t length;
};
```

## Tex
Stores ingame text
#### File structure:
* Header (1000 bytes)
* Strings, UTF-16LE, separated by zeros
* Padding to 301000 bytes

#### Header:
The header is a series of uint32_t's, each containing the offset of one "logical section"
from the header in characters. For example, 197 means the sections is located at 1000+197*2=1394.

## Cfg
Binary config file, always 826 bytes long. Assuming
the file is filled with zeros, change the following offsets.

#### Offsets:
* 0x46: Username (UTF-16LE)
* 0x23A: The string "Campai" (UTF-16LE)
* 0x246: Game speed (uint8)
* 0x24A: Bubble help flag (uint8)
* 0x24E: Resolution (uint8)
* 0x25A: Sound enabled flag (uint8)
* 0x25E: Music volume (uint8, 0-100)
* 0x262: SFX volume (uint8, 0-100)
* 0x26A: Number of unlocked campaign missions (military, 1-21)
* 0x26E: Number of unlocked campaign missions (economic, 22-25)
* 0x266: Speech volume (uint8, 0-100)
* 0x292: Mouse pointer (uint8, 1 or 2)

## Music
Songs (.raw file ending) are stored as 16-bit unsigned PCM at 44100 hz.

Sound effects are encoded in IMA ADPCM and stored as standard wav files.