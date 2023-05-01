# PAF Video Technology
**English:**  
PAF Video Technology is video format developed by Continuum Entertainment between 1996 and 2001, The version used in the game is 2.0  

>Note: Using PAFs created using PafCreator.py may cause game crash, Alt-F4 and Alt-Tab does not work, if it happens press Ctrl+Alt+Del, Change User, Back to Desktop, Win+R, taskmgr, ArrowDown until select Outlive.exe, Delete

**Português:**  
PAF Video Technology é um formato de vídeo desenvolvido pela Continuum Entertainment entre 1996 e 2001, A Versão usada no jogo é a 2.0  

>Obs: O uso de PAFs criados usando PafCreator.py pode fazer o jogo travar, Alt-F4 e Alt-Tab não funcionam, se isso acontecer pressione Ctrl+Alt+Del, Trocar usuário, Volte para a área trabalho, Win+R, taskmgr, Seta para Baixo até selecionar Outlive.exe, Delete

## Structure
### Header (128 bytes)
```
0-7:    Magic "PAF 2.0"                                          [50 41 46 20 32 2E 30 1A]
8-11:   Frame count
12-15:  Width
16-19:  Height
20-23:  FPS                    (15)
24-27:  Unknown                (Cutscene = 600000, Menu = 200000)
28-31:  Has audio              (no = 0, yes = 1)
32-35:  Bytes per Sample       (if has audio = 2)
36-39:  Slices count           (palettes + frames + audios + captions)
40-43:  Size                   (without Header (Total_size - 128))
44-47:  Unknown                (Probably Related with RAM, Game Crashs if value is low)
48-51:  Unknown                (Probably Related with RAM, Game Crashs if value is low)
52-55:  Unknown                (Cutscene = 8, Menu = 65535)
56-59:  Audio Bytes per Second (default = 44100)                 [44 AC 00 00]
60-127: Empty
```
### Data types (4 bytes)
	1 - Palette     [01 00 00 00]
	2 - Audio       [02 00 00 00]
	3 - Captions    [03 00 00 00]
	4 - Frame       [04 00 00 00]

### Palette
24-bit color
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
12-15:       Final Frame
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

**Example Section**  
![Example Section](https://github.com/Edu371/Outlive/blob/main/Examples/section.png)  

**Mode 0**  
Add a transparent section RGBA (0, 0, 0, 0)  
keeping the section of previous frame  
![](https://github.com/Edu371/Outlive/blob/main/Examples/section0.png)  

**Mode 1**  
Multiply pixel 0 by 16  
![](https://github.com/Edu371/Outlive/blob/main/Examples/section1.png)  

**Mode 2**  
Multiply pixels 0, 1, 2, 3 by 4  
![](https://github.com/Edu371/Outlive/blob/main/Examples/section2.png)  

**Mode 3**  
Multiply pixels 0, 1 by 4  
Multiply and pixel 2 by 8  
![](https://github.com/Edu371/Outlive/blob/main/Examples/section3.png)  

**Mode 4**  
Multiply pixels 0, 1 by 4  
Add pixel 0 * 4 in index 8  
Multiply pixel 2 by 4  
![](https://github.com/Edu371/Outlive/blob/main/Examples/section4.png) 
 
**Mode 5**  
Multiply pixel 0 by 8  
Multiply pixels 1, 2 by 4  
![](https://github.com/Edu371/Outlive/blob/main/Examples/section5.png)  

**Mode 6**  
Multiply pixels 4, 5, 6 by 4  
![](https://github.com/Edu371/Outlive/blob/main/Examples/section6.png)  

**Mode 7**  
Multiply pixels 0, 5, 6 by 4  
![](https://github.com/Edu371/Outlive/blob/main/Examples/section7.png)  

**Mode 8**  
Multiply pixels 0, 1, 2 by 4  
![](https://github.com/Edu371/Outlive/blob/main/Examples/section8.png)  

**Mode 9**  
Multiply pixels 0, 1, 6 by 4  
![](https://github.com/Edu371/Outlive/blob/main/Examples/section9.png)  

**Mode A**  
Multiply pixels 0, 1 by 4  
![](https://github.com/Edu371/Outlive/blob/main/Examples/sectionA.png)  

**Mode B**  
Multiply pixels 4, 9 by 4  
![](https://github.com/Edu371/Outlive/blob/main/Examples/sectionB.png)  

**Mode C**  
Multiply pixels 8, 9 by 4  
![](https://github.com/Edu371/Outlive/blob/main/Examples/sectionC.png)  

**Mode D**  
Multiply pixels 0, 5 by 4  
![](https://github.com/Edu371/Outlive/blob/main/Examples/sectionD.png)  

**Mode E**  
Default mode, no modification  
![](https://github.com/Edu371/Outlive/blob/main/Examples/section.png)  

**Mode F**  
Add X transparent sections RGBA (0, 0, 0, 0)  
X = 17 + (next Mode - 14)

### Sections  
12-bit per pixel  
a section have 16 pixels (24 bytes)  

![](https://github.com/Edu371/Outlive/blob/main/Examples/semi-section.png)  
![](https://github.com/Edu371/Outlive/blob/main/Examples/sections_order.png)
![](https://github.com/Edu371/Outlive/blob/main/Examples/indicator.png)  