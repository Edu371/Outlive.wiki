# Outlive Map File

### Header
```
0-3: Magic     ("OM") [4F 4D 00 00]
4-7: Unknown
8-11: Size     (Total)
12-15: Unknown (3776) [C0 0E 00 00]
16-19: Empty
20-23: Width
24-27: Height
28-31: Teams Ammount
32-35: Objects Ammount
36-39: Especial Effects Ammount (Especial Objects)
40-43: Has Password (0 = No, 1 = Yes)
44-47: Unknown
48-51: Unknown
52-53: Protected (0 = No, 1 = Yes) (Campaign Maps are Protected)
54-57: Size (Without Audio) (Audio Offset)
58-73: Unknown
74-77: Version ("1.00")
78-175: Empty
176-207: Title (Unused)
208-239: Title
240-431: Description
432-447: Password Encrypted
448-1983: Initial Text
1984-3519: Final Text
3520-3583: Initial Audio
3584-3647: Final Audio
```
### Audio
```
0-3: Audio Ammount
Audio Header (184 bytes)
    0-43: WAV Header
    44-171: Empty
    172-175: Unknown
    176-179: Size
    180-183: Offset 
```
### Heróis (544 bytes) (8 Heróis)
```
Herói (68 bytes)
    0-27: Nome
    28-29: Dano1
    30-31: Dano2
    32-33: UNKNOWN
    34-35: Vida
    36: Cor
    37: Blindagem
    38: Raio de Tiro
    39: Raio de Visão
    40: ícone (Maxwell = 56)
    41-48: SoundSet1 (8 sons, 1 byte cada) (some 306 para obter o id do som)
    49-56: SoundSet2 (8 sons, 1 byte cada) (some 306 para obter o id do som)
    57-64: SoundSet3 (8 sons, 1 byte cada) (some 306 para obter o id do som)
    65: SoundSet1_ammount
    66: SoundSet2_ammount
    67: SoundSet3_ammount
```