# [GRAPH_SPR]
default offset: 4108

# [SUBPALETA]
default offset: 12481239  
**16-bit color**
### Header (968 bytes)
```
0-3: palettes ammount  (60)                      [3C 00 00 00]
4-7: size              (without header) (715776) [00 EC 0A 00]
Palettes (16 bytes):
    0-3: offset
    4-7: palette_id
    8-11: variations
    12-15: layers (colors= layers * 256)
```