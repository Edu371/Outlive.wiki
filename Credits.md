# [CREDITS_INFO]

Is possible add more colors  

### Header (4041 Bytes)
```
0-3: Color Count        (3)               [03 00 00 00]
4-7: Sections Count     (268)             [0C 01 00 00]
8-11: Text Size         (4084)            [F4 0F 00 00]
12-14: Color1        RGB(255, 255, 255)   [FF FF FF]
15-17: Color2        RGB(0, 192, 192)     [00 C0 C0]
18-20: Color3        RGB(0, 255, 255)     [00 FF FF]
Sections (15 Bytes):
    0-3:  Offset        (Real Offset = Offset + Header size)
    4:  Font Size
    5:  Color
    6-14: Garbage
```