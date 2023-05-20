# [GRAPH_INT_*_ *]
EN: Contains Game HUD, Cursor and Icons  
PT: Contém o HUD, Cursored e Ícones do Jogo
### Header (20 bytes)
```
0-3:   Magic            [01 00 00 00]
4-7:   Image Count (41) [29 00 00 00]
8-11:  Unknown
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