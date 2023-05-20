# [GRAPH_INT_*_ *]
EN: Contains Game HUD, Cursor and Icons  
PT: Contém o HUD, Cursored e Ícones do Jogo
### Header (20 bytes)
```
0-3:   Magic            [01 00 00 00]
4-7:   Image Count (41) [29 00 00 00]
8-11:  Sections Ammount
12-15: Sprites Ammount
16-19: Sprites Section Size
```
### Image
```
0-3:   Section Width
4-7:   Section Height
8-11:  Horizontal Sections
12-15: Vertical Sections
16-19: Unknown
20-(20+size): IMAGE
```
# [SIMBOLO_*_ *]
indicates what subpalette of [SUBPALETA] is used in sprite
### Header (4 bytes)
```
0-3: ammount (423) [A7 01 00 00]
```
little-endian signed
### Section (19 bytes)
```
0:  Use Internal Palette (if 1: uses [GRAPH_INT_*_ *] palette, if 0: uses [SUBPALETA] palette)
1-4: spite_id            (13121 + n)
5-6: palette_id          ([SUBPALETA] id)
7-10: button_id          (13121 + n)
11-14: button_palette_id (Unknown Location)
15-18: thumbnail_id      (13121 + n) (Uses palette_id palette)
```