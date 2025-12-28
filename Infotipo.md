# [INFOTIPO]
EN: Contains all units and buildings infos (name, life, armor, cost, damage, view distance, attack distance, sprite_id)  
PT: Contém informação de todas as unidades e contruções (nome, vida, blindagem, preço, dano, distancia de visão, distancia de ataque, sprite_id)

default offset: 113622304  
### Header (4 bytes)
```
0-3: amount (331) [4B 01 00 00]
```
### Section (911 bytes)
```
0-3: id

4-7:   Empty                  (animation_1)
8-9:   animation_position_x   (animation_1)
10-11: animation_position_y   (animation_1)
12:    width                  (animation_1)
13:    height                 (animation_1)
14-15: initial_sprite         (animation_1)
16: has_multiple_directions   (animation_1)
17: Unknown                   (animation_1)

18-21: Empty                  (animation_2)
22-23: animation_position_x   (animation_2)
24-25: animation_position_y   (animation_2)
26:    width                  (animation_2)
27:    height                 (animation_2)
28-29: initial_sprite         (animation_2)
30: has_multiple_directions   (animation_2)
31: Unknown                   (animation_2)

32-35: Empty                  (animation_3)
36-37: animation_position_x   (animation_3)
38-39: animation_position_y   (animation_3)
40:    width                  (animation_3)
41:    height                 (animation_3)
42-43: initial_sprite         (animation_3)
44: has_multiple_directions   (animation_3)
45: Unknown                   (animation_3)

46-49: Empty                  (animation_4)
50-51: animation_position_x   (animation_4)
52-53: animation_position_y   (animation_4)
54:    width                  (animation_4)
55:    height                 (animation_4)
56-57: initial_sprite         (animation_4)
58: has_multiple_directions   (animation_4)
59: Unknown                   (animation_4)

60-63: Empty                  (animation_5)
64-65: animation_position_x   (animation_5)
66-67: animation_position_y   (animation_5)
68:    width                  (animation_5)
69:    height                 (animation_5)
70-71: initial_sprite         (animation_5)
72: has_multiple_directions   (animation_5)
73: Unknown                   (animation_5)

74-77: Empty                  (animation_6 or unit shadow)
78-79: animation_position_x   (animation_6 or unit shadow)
80-81: animation_position_y   (animation_6 or unit shadow)
82:    width                  (animation_6 or unit shadow)
83:    height                 (animation_6 or unit shadow)
84-85: initial_sprite         (animation_6 or unit shadow)
86: has_multiple_directions   (animation_6 or unit shadow)
87: Unknown                   (animation_6 or unit shadow)

88: animation_1_offset
89: animation_2_offset
90: animation_3_offset
91: animation_4_offset
92: animation_5_offset
93: animation_6_offset
94-95: Empty
96-351: Animation
352-353: offset_x (signed) (relative to the center, sum 144 to get absolute value)
354-355: offset_y (signed) (relative to the center, sum 96 to get absolute value)
356: type (0 = Unit, 1 = Building, 2 = Projectiles/Explosions)
357: Animation_ammount
358: Unknown
359: width        (REAL) <---------
360: height       (REAL) <---------
361-363: Unknown
364-387: button_ids_1 (16bit) (up to 12 buttons)
388-411: button_ids_2 (16bit) (up to 12 buttons)
412-435: button_ids_3 (16bit) (up to 12 buttons)
436-459: button_ids_4 (16bit) (up to 12 buttons)
460:     button_amount_1
461:     button_amount_2
462:     button_amount_3
463:     button_amount_4
464-488: Unknwon
489: attack_speed_1 (ticks per attack) (divide by 15 to get time in seconds)
490: attack_speed_2 (ticks per attack) (divide by 15 to get time in seconds)
491: attack1_omnidirectional
492: attack2_omnidirectional
493-494: attack1_projectile_id
495-496: attack2_projectile_id
497: Attacks1 (least significant bit = terrestrial unit, then aerial unit, then building (2 = attacks only aerial, 5 = dont attacks aerial, 7 = attacks all))
498: Attacks2 (least significant bit = terrestrial unit, then aerial unit, then building (2 = attacks only aerial, 5 = dont attacks aerial, 7 = attacks all))
499-500: Damage_1
501-502: Damage_2
503-530: Name
531-532: ring_sprite_id
533-534: ring_sprite_offset_x
535-536: ring_sprite_offset_y
537-545: Unknown
546-547: HP
548-549: SP (FFFF = No)
550: Armor
551: Attack Distance
552: Empty
553: View Distance
554: type (0 = aerial, 1 = terrestrial)
555-563: Unknown
564-565: Price
566-567: build_time (divide by 5 to get time in seconds)
568-571: Unknown
572:     Race (0=Human, 1=Robot, 3=environment)
573-576: Unknown
577-578: SoundSet_offset  (SoundSet1)
579-580: SoundSet_offset2 (SoundSet2, SoundSet3)
581-588: SoundSet1 (8 sons, 1 byte cada) (interação)
589-596: SoundSet2 (8 sons, 1 byte cada) (movimentação)
597-604: SoundSet3 (8 sons, 1 byte cada) (ataque)
605: SoundSet1_amount
606: SoundSet2_amount
607: SoundSet3_amount
608: Speed
609-610: Unknown
611-612: Peso
613-616: Unknown
617-618: habilidade_1 / peso máximo carregável (transportadores)
619-623: Unknown
624-703: Unknown (buildings only ?)
704-751: Sections (0=empty, 1=full, 2=building_spot?, 3=resources_transfer_spot, 4=building_spot?(leaves after building))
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
832-856: Unknown
857-858: energy_ring_sprite_id ???
859-863: Unknown
864-865: smoke_offset_x
866-867: smoke_offset_y
868-869: energy generation
870-871: energy consumption
872-880: Unknown
881-884: Resources Processing / Extraction (QG, refinary, extractor)
885-888: Resources Capacity                (QG, refinary)
889-910: Unknown
```

### Unknown (33224 bytes)
relacionado a seleção de unidades
default offset in infotipo: 301545
```
0-3: size (33220) [C4 81 00 00]
4-33223: Unknown
```

### Doodads (14452 bytes)
default offset in infotipo: 334769

6x8 grid for multi sprite buildings

order: top to down then left to right

the value is added to sprite_id_stage_* to determine the sprite id

FF means no sprite

```
0-3: amount (301) [2D 01 00 00]
Sections (48 bytes):
    0-47: Grid
```