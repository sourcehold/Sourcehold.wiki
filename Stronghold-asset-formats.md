# File formats
The following descriptions assume little-endian is used.

## Tgx
#### File outline:
* Header (8 bytes)
* Compressed pixel data

#### Header:
1. uint32: Width
2. uint32: Height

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

#### Header:
1. uint16: Magic number (always 0x4040)
2. uint16: Unknown (Padding?)
3. 2 x uint32 : Unknown
4. uint32: Number of entries
5. uint32: Unknown
6. uint32: Type of stored entries
7. 14 x uint32: Unknown
8. uint32: Data size
9. uint32: Unknown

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
Stores one header for each of the following images. Header as follows:
1. uint16: Width
2. uint16: height
3. uint16: Image x offset
4. uint16: Image y offset
5. uint8: Part ID
6. uint8: Number of sub-parts
7. uint16: Y offset of the tile (if any)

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

#### Section header:
1. uint32_t: Unknown
2. uint32_t: Unknown (some sort of flag?)
3. uint32_t: Unknown (some sort of flag?)
4. uint16_t: Unknown
5. uint32_t: Number of characters in string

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
