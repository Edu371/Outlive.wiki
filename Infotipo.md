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
12: width
13: height
14-15: initial_sprite (if unit)
16-19: Unknown (1057) [21 04 00 00]
20-25: Empty
26: width  (especial animation)
27: height (especial animation)
28-29: initial_sprite (especial animation)
30-81: Empty
82: width  (only in unit)
83: height (only in unit)
84-85: shadow_sprite (only in unit)
86-358: Unknown
359: width  (only in unit)
360: height (only in unit)
361-496: Unknown
497-498: Unknown ???????
499-500: Damage_1
501-502: Damage_2
503-527: Name
528-545: Unknown ?????????
546-547: HP
548-549: Unknow
550: Armor
551: Attack Distance
552: ?????????
553: View Distance
554-563: Unknown
564-565: Price
566-567: ????????
```