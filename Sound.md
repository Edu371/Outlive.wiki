# [SOUND]
**Audio Raw PCM signed 16-bit little-endian 22050hz**
### Header (17692 bytes)
```
0-3: Sound Ammount     (489)   [E9 01 00 00]
4-7: Unknown           (2)     [02 00 00 00]
8-11: Sample Rate      (22050) [22 56 00 00]
12-15: Bits per Sample (16)    [10 00 00 00]
Section (32 bytes):
    0-3: Unknown
    4-7: Empty
    8-11: Unknown
    12-15: Size
    16-19: Unknown [FF FF FF FF]
    20-23: Unknown
    24-27: Offset (real_offset = (offset - 157604)) (yes, it makes no sense)
    28-31: Unit_id (0 = other)
```