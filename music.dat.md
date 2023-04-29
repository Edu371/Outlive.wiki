EN: File that contains 7 musics  
PT: Arquivo que contém as 7 musicas  

**Audio Raw PCM 16-bit little-endian stereo 22050hz**

### Header (100 bytes)
```
0-11: Magic "    [MUSIC] "    [01 00 00 00 5B 4D 55 53 49 43 5D 00]
12-35: Empty
36-39: Unknown     (40)       [28 00 00 00]
40-43: Music Count (7)        [07 00 00 00]
44-47: Offset_1    (0)        [00 00 00 00]
48-51: Size_1      (6167360)  [40 1B 5E 00]
52-55: Offset_2    (6167360)  [40 1B 5E 00]
56-59: Size_2      (19223188) [94 52 25 01]
60-63: Offset_3    (25390548) [D4 6D 83 01]
64-67: Size_3      (16234492) [FC B7 F7 00]
68-71: Offset_4    (41625040) [D0 25 7B 02]
72-75: Size_4      (17100800) [00 F0 04 01]
76-79: Offset_5    (58725840) [D0 15 80 03]
80-83: Size_5      (13729792) [00 80 D1 00]
84-87: Offset_6    (72455632) [D0 95 51 04]
88-91: Size_6      (12585984) [00 0C C0 00]
92-95: Offset_7    (85041616) [D0 A1 11 05]
96-99: Size_7      (10360832) [00 18 9E 00]
```