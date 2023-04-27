# Outlive.dat

**English:**  
Game Main File that contains Sprites, SFX, Images, Strings, Campaign, etc.  

**Português:**  
Arquivo Principal do Jogo, contém Sprites, Efeitos Sonoros, Imagens, Strings, Campanha, etc.  

### Header  (4108 bytes)
```
0-3: Sections ammount  (114)  [72 00 00 00]  
Sections (36 bytes):
  0-31:  Section Name
  32-35: Offset
```

**Header.py** output:  

```
[GRAPH_SPR]                      4108
[SUBPALETA]                      12481239
[GUARD_MSK]                      13197983
[FOG_MSK]                        13228747
[STRING]                         13275855
[MOVE]                           13293815
[SOUND]                          13299861
[HELP]                           43604505
[HELP_KEY]                       43642490
[MARKET]                         43644130
[INTELLIGENCE]                   43644330
[GRAPH_MENU]                     43644510
[GRAPH_MENU_TELA_1]              49311567
[GRAPH_MENU_TELA_2]              49926007
[GRAPH_MENU_TELA_3]              50540447
[GRAPH_MENU_TELA_4]              51154887
[GRAPH_MENU_TELA_5]              51769327
[GRAPH_MENU_TELA_6]              52383767
[GRAPH_MENU_TELA_7]              52998207
[GRAPH_MENU_TELA_8]              53612647
[GRAPH_MENU_TELA_9]              54227087
[GRAPH_MENU_TELA_10]             54841527
[GRAPH_MENU_TELA_11]             55455967
[GRAPH_MENU_TELA_12]             56070407
[GRAPH_MENU_TELA_13]             56684847
[GRAPH_MENU_TELA_14]             57299287
[GRAPH_MENU_TELA_15]             57913727
[GRAPH_MENU_TELA_16]             58528167
[GRAPH_MENU_TELA_17]             59142607
[GRAPH_MENU_TELA_18]             59757047
[GRAPH_MENU_TELA_19]             60371487
[SOUND_MENU]                     60985927
[CONST_MENU]                     61062497
[HOT_MENU]                       61063589
[STRING_MENU]                    61143268
[FONT_MENU]                      61152586
[MOUSE_ANIM_MENU]                61153566
[MENU_INFO]                      61153718
[CAMPAIGN]                       61241482
[CREDITS_INFO]                   113614179
[INFOTIPO]                       113622304
[PICT_INIT]                      113971525
[PICT_MAIN_640]                  114607241
[PICT_MAIN_800]                  115690089
[PICT_MAIN_1024]                 117386057
[PICT_MULTI_640]                 120161641
[PICT_MULTI_800]                 121244489
[PICT_MULTI_1024]                122940457
[PICT_HUMAN_640]                 125716041
[PICT_HUMAN_800]                 126798889
[PICT_HUMAN_1024]                128494857
[PICT_ROBOT_640]                 131270441
[PICT_ROBOT_800]                 132353289
[PICT_ROBOT_1024]                134049257
[PICT_COOP_640]                  136824841
[PICT_COOP_800]                  137907689
[PICT_COOP_1024]                 139603657
[GRAPH_INT_ROB_640]              142379241
[MAPA_CEL_ROB_640]               143852489
[MOUSE_ANIM_ROB_640]             143864108
[CONST_ROB_640]                  143866628
[HOT_ROB_640]                    143867832
[FONT_ROB_640]                   143980955
[SIMBOLO_ROB_640]                143982667
[GRAPH_INT_ROB_800]              143990708
[MAPA_CEL_ROB_800]               146019712
[MOUSE_ANIM_ROB_800]             146031331
[CONST_ROB_800]                  146033851
[HOT_ROB_800]                    146035055
[FONT_ROB_800]                   146148178
[SIMBOLO_ROB_800]                146149890
[GRAPH_INT_ROB_1024]             146157931
[MAPA_CEL_ROB_1024]              149248643
[MOUSE_ANIM_ROB_1024]            149260262
[CONST_ROB_1024]                 149262782
[HOT_ROB_1024]                   149263986
[FONT_ROB_1024]                  149377109
[SIMBOLO_ROB_1024]               149378821
[GRAPH_INT_HUM_640]              149386862
[MAPA_CEL_HUM_640]               150860648
[MOUSE_ANIM_HUM_640]             150872267
[CONST_HUM_640]                  150874787
[HOT_HUM_640]                    150875991
[FONT_HUM_640]                   150989114
[SIMBOLO_HUM_640]                150990826
[GRAPH_INT_HUM_800]              150998867
[MAPA_CEL_HUM_800]               153028816
[MOUSE_ANIM_HUM_800]             153040435
[CONST_HUM_800]                  153042955
[HOT_HUM_800]                    153044159
[FONT_HUM_800]                   153157282
[SIMBOLO_HUM_800]                153158994
[GRAPH_INT_HUM_1024]             153167035
[MAPA_CEL_HUM_1024]              156289098
[MOUSE_ANIM_HUM_1024]            156300717
[CONST_HUM_1024]                 156303237
[HOT_HUM_1024]                   156304441
[FONT_HUM_1024]                  156417564
[SIMBOLO_HUM_1024]               156419276
[MAPED_GRAPH]                    156427317
[MAPED_WINGRAPH]                 156642294
[MAPED_FONT]                     162449026
[MAPED_CONST]                    162450738
[MAPED_NEW_OPTIONS]              162450998
[MAPED_TRIG_INFO]                162464358
[MAPED_STRING]                   162516782
[TERRAIN_FOREST]                 162536142
[MAPED_FOREST_DOODADS]           165330090
[MAPED_FOREST_INFO]              165345094
[TERRAIN_URBAN]                  165365366
[MAPED_URBAN_DOODADS]            167238530
[MAPED_URBAN_INFO]               167251734
[RESEARCH_BUTTON]                167272006
[RESEARCH]                       167280154
```