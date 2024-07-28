# [INFOTIPO]
EN: Contains all units and buildings infos (name, life, armor, cost, damage, view distance, attack distance, sprite_id)  
PT: Contém informação de todas as unidades e contruções (nome, vida, blindagem, preço, dano, distancia de visão, distancia de ataque, sprite_id)

default offset: 113622304  
### Header (4 bytes)
```
0-3: ammount (331) [4B 01 00 00]
```
### Section (911 bytes)
```
0-3: id
4-7: Empty
8-11: Unknown
12: width  (animation_1)
13: height (animation_1)
14-15: initial_sprite (animation_1)(unit)
16-19: Unknown
20-25: Unknown
26: width  (animation_2)
27: height (animation_2)
28-29: initial_sprite (animation_2)
30-81: Empty
82: width  (only in unit)
83: height (only in unit)
84-85: shadow_sprite (only in unit)
86-358: Unknown
359: width        (REAL) <---------
360: height       (REAL) <---------
361-496: Unknown
497-498: Unknown
499-500: Damage_1
501-502: Damage_2
503-527: Name
528-545: Unknown
546-547: HP
548-549: SP (FFFF = No)
550: Armor
551: Attack Distance
552: Unknown
553: View Distance
554-563: Unknown
564-565: Price
566-610: Unknown
611-612: Peso
613-616: Unknown
617-618: habilidade_1 / peso máximo carregável (transportadores)
619-751: Unknown
752-753: initial_sprite (buildings only)
754-910: Unknown
```

### Unknown (33224 bytes)
default offset in infotipo: 301545
```
0-3: size (33220) [C4 81 00 00]
4-33223: Unknown
```

### Doodads (33224 bytes)
default offset in infotipo: 334769

6x8 grid for multi sprite buildings

order: top to down then left to right

the value is added to sprite_id_stage_* to determine the sprite id

FF means no sprite

```
0-3: ammount (301) [2D 01 00 00]
Sections (48 bytes):
    0-47: Grid
```