# PAF Video Technology
**English:**  
PAF Video Technology is video format developed by Continuum Entertainment between 1996 and 2001, The version used in the game is 2.0

**Português:**  
PAF Video Technology é um formato de vídeo desenvolvido pela Continuum Entertainment entre 1996 e 2001, A Versão usada no jogo é a 2.0
## Structure
### Header (128 bytes)
```
0-7:    Magic "PAF 2.0"
8-11:   Frame count
12-15:  Width
16-19:  Height
20-23:  FPS
24-27:  Unknown                (Cutscene = 600000, Menu = 200000)
28-31:  Has audio              (no = 0, yes = 1)
32-35:  Bytes per Sample
36-39:  Slices count           (palettes + frames + audios + captions)
40-43:  Size                   (without Header (Total_size - 128))
44-47:  Unknown                (Probably Related with RAM, Game Crashs if value is low)
48-51:  Unknown                (Probably Related with RAM, Game Crashs if value is low)
52-55:  Unknown                (Cutscene = 8, Menu = 65535)
56-59:  Audio Bytes per Second (default = 44100) [44 AC 00 00]
60-127: Empty
```
### Data types (4 bytes)
	1 - Palette     [01 00 00 00]
	2 - Audio       [02 00 00 00]
	3 - Captions    [03 00 00 00]
	4 - Frame       [04 00 00 00]

### Palette
```
0-3:         Data Type                                  [01 00 00 00]
4-7:         Size (12288) (4096 (colors) * 3 (24-bit))  [00 30 00 00]
8-(8+Size):  Data
```
### Audio
Raw PCM signed 16-bit little-endian 22050hz
```
0-3:          Data Type       [02 00 00 00]
4-7:          Size (44104)    [48 AC 00 00]
8-11:         Empty
12-(12+Size): Data
```

### Captions
Charset ISO-8859-1
```
0-3:         Data Type                              [03 00 00 00]
4-7:         Size
8-11:        Language (0 = Português, 1 = English)
12-15:       Unknown  (302)                         [2E 01 00 00]
16-(8+size): Text
```

### Frame
```
0-3:                          Data Type [04 00 00 00]
4-7:                          Size
8-11:                         Copy Table Size (sections_count / 2 + 6)
12-(8+Copy_Table_size):       Copy_Table
(8+Copy_Table_size)-(8+Size): Data
```

## Frame Structure
### Copy Table
4-bit indicators (16 modes)  

**Mode 0**  
Add a transparent section RGBA (0, 0, 0, 0)  
keeping the section of previous frame  

**Mode 1**  
Multiply first pixel of section by 16  
Unmodified Section:  
![Example Section](https://github.com/Edu371/Outlive/blob/main/Examples/section.png)  
Mode 1:  
![](https://github.com/Edu371/Outlive/blob/main/Examples/section1.png)  
**Mode 2**  
**Mode 3**  
**Mode 4**  
**Mode 5**  
**Mode 6**  
**Mode 7**  
**Mode 8**  
**Mode 9**  
**Mode A**  
**Mode B**  
**Mode C**  
**Mode D**  
**Mode E**  
Default mode, no modification  
![Example Section](https://github.com/Edu371/Outlive/blob/main/Examples/section.png)  
**Mode F**  

### Sections