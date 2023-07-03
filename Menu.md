16-bit Images
# [GRAPH_MENU]
8 images  
### Header (20 bytes)
```
0-3:   Magic                          [01 00 00 00]
4-7:   Image Count          (8)       [08 00 00 00]
8-11:  Sections Ammount     (1804)    [0C 07 00 00]
12-15: Sprites Ammount      (2718)    [9E 0A 00 00]
16-19: Sprites Section Size (1874853) [A5 9B 1C 00]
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
Real Width = section_width * horizontal_sections  
Real Height = section_height * vertical_sections  
size = width * height * 2  

# [GRAPH_MENU_TELA_*]
1 image per GRAPH_MENU_TELA_*  
Graph_Menu_Tela_1 is a blank image, has no use
### Header (20 bytes)
```
0-3:   Magic                      [01 00 00 00]
4-7:   Image Count      (1)       [01 00 00 00]
8-11:  Sections Ammount (300)     [2C 01 00 00]
12-15: Unknown
16-19: Unknown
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
Real Width = section_width * horizontal_sections  
Real Height = section_height * vertical_sections  
size = width * height * 2 

# [MENU_INFO]

### Header (8 bytes)
```
0-3: background_count       (25) [19 00 00 00]
4-7: menu_count    (32) [20 00 00 00]
```

### Background (300 bytes)
```
0-11: Paf_name
12-39: unknown
40-43: Paf_x
44-47: Paf_y
48-299: unknown
```

### Menu (2508 bytes)
```
0-23:      Label_text
24-95:     unknown
96-1295:   menu_sprites_id
1296-2495: shadow_sprites_id
2496-2499: Background_id
2500-2503: Label_x (Center alignment)
2504-2507: Label_y (North alignment)
```