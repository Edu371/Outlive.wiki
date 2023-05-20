# [GRAPH_SPR]
default offset: 4108  
[INFOTIPO](https://github.com/Edu371/Outlive/wiki/Infotipo) indicates what subpalette of [SUBPALETA] is used in sprite, if not, is used a palette in [GRAPH_SPR] indicated by palette_offset
### Header (262440 bytes)
```
0-3:   Magic                      [01 00 00 00]
4-7:   Image Count      (0)       [00 00 00 00]
8-11:  Sections Ammount (0)       [00 00 00 00] 
12-15: Sprite ammount (13121) [41 33 00 00]
16-19: size (without header) (12214691)
Sections (20 bytes):
    0-3: image_offset
    4-7: palette_offset
    8-11: width
    12-15: height
    16-20: shades (colors= shades * 256)
```
### Sprite
8-bit  
**Jumper**
```
0-1: y_jump (Signed)
2-3: x_jump (Signed) (divised by 2)
4-4: next jumper 
```
**when jumper equals [FF FF FF FF FF] is the end of sprite**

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
    12-15: shades (colors= shades * 256)
```