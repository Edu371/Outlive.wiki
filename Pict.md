# [PICT_*]
only [PICT_INIT] is used in game, the others are useless  
16-bit Image
### Header
```
0-3: Image count
4-7: Size (total_size - header_size) (header_size = (image_count + 1) * 12)
8-11: bpp (16) [10 00 00 00]
Image (12 bytes):
    0-3: offset
    4-7: width
    8-11: height
```