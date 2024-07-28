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
752-753: sprite_id_stage_1         (buildings only)
754-755: doodads_id_1              (buildings only)
756-757: sprite_id_stage_2         (buildings only)
758-759: doodads_id_2              (buildings only)
760-761: sprite_id_stage_3         (buildings only)
762-763: doodads_id_3              (buildings only)
764-765: sprite_id_stage_4         (buildings only)
766-767: doodads_id_4              (buildings only)
768-769: sprite_id_stage_5         (buildings only)
770-771: doodads_id_5              (buildings only)
772-773: sprite_id_stage_6         (buildings only)
774-775: doodads_id_6              (buildings only)
776-777: sprite_id_stage_7         (buildings only)
778-779: doodads_id_7              (buildings only)
780-781: sprite_id_stage_8         (buildings only)
782-783: doodads_id_8              (buildings only)
784-785: sprite_id_stage_9         (buildings only)
786-787: doodads_id_9              (buildings only)
788-789: sprite_id_stage_10        (buildings only)
790-791: doodads_id_10             (buildings only)
792-793: shadow_sprite_id_stage_1  (buildings only)
794-795: shadow_doodads_id_1       (buildings only)
796-797: shadow_sprite_id_stage_2  (buildings only)
798-799: shadow_doodads_id_2       (buildings only)
800-801: shadow_sprite_id_stage_3  (buildings only)
802-803: shadow_doodads_id_3       (buildings only)
804-805: shadow_sprite_id_stage_4  (buildings only)
806-807: shadow_doodads_id_4       (buildings only)
808-809: shadow_sprite_id_stage_5  (buildings only)
810-811: shadow_doodads_id_5       (buildings only)
812-813: shadow_sprite_id_stage_6  (buildings only)
814-815: shadow_doodads_id_6       (buildings only)
816-817: shadow_sprite_id_stage_7  (buildings only)
818-819: shadow_doodads_id_7       (buildings only)
820-821: shadow_sprite_id_stage_8  (buildings only)
822-823: shadow_doodads_id_8       (buildings only)
824-825: shadow_sprite_id_stage_9  (buildings only)
826-827: shadow_doodads_id_9       (buildings only)
828-829: shadow_sprite_id_stage_10 (buildings only)
830-831: shadow_doodads_id_10      (buildings only)
832-910: Unknown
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