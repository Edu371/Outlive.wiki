# [TERRAIN_*]
EN: Contains Terrain Textures  
PT: Contém as texturas do terreno  

**24-bit palettes**  
**8-bit texture**
### Header
```
0-3: Textures ammount
4-7: palettes ammount
8-11: size (total_size - (12 + textures_ammount * 16) - (palettes_ammount * 768))
Section (16 bytes):
    0-3:   offset
    4-7:   palette
    8-11:  unknown
    12-15: unknown
Palette (768 bytes) * palettes_ammount
```