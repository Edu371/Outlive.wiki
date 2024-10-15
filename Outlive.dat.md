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
<pre>
<a href="./Sprite">[GRAPH_SPR]</a>                      4108
<a href="./Sprite">[SUBPALETA]</a>                      12481239
[GUARD_MSK]                      13197983
[FOG_MSK]                        13228747
[STRING]                         13275855
[MOVE]                           13293815
<a href="./Sound">[SOUND]</a>                          13299861
[HELP]                           43604505
[HELP_KEY]                       43642490
[MARKET]                         43644130
[INTELLIGENCE]                   43644330
<a href="./Menu">[GRAPH_MENU]</a>                     43644510
<a href="./Menu">[GRAPH_MENU_TELA_1]</a>              49311567
<a href="./Menu">[GRAPH_MENU_TELA_2]</a>              49926007
<a href="./Menu">[GRAPH_MENU_TELA_3]</a>              50540447
<a href="./Menu">[GRAPH_MENU_TELA_4]</a>              51154887
<a href="./Menu">[GRAPH_MENU_TELA_5]</a>              51769327
<a href="./Menu">[GRAPH_MENU_TELA_6]</a>              52383767
<a href="./Menu">[GRAPH_MENU_TELA_7]</a>              52998207
<a href="./Menu">[GRAPH_MENU_TELA_8]</a>              53612647
<a href="./Menu">[GRAPH_MENU_TELA_9]</a>              54227087
<a href="./Menu">[GRAPH_MENU_TELA_10]</a>             54841527
<a href="./Menu">[GRAPH_MENU_TELA_11]</a>             55455967
<a href="./Menu">[GRAPH_MENU_TELA_12]</a>             56070407
<a href="./Menu">[GRAPH_MENU_TELA_13]</a>             56684847
<a href="./Menu">[GRAPH_MENU_TELA_14]</a>             57299287
<a href="./Menu">[GRAPH_MENU_TELA_15]</a>             57913727
<a href="./Menu">[GRAPH_MENU_TELA_16]</a>             58528167
<a href="./Menu">[GRAPH_MENU_TELA_17]</a>             59142607
<a href="./Menu">[GRAPH_MENU_TELA_18]</a>             59757047
<a href="./Menu">[GRAPH_MENU_TELA_19]</a>             60371487
[SOUND_MENU]                     60985927
[CONST_MENU]                     61062497
[HOT_MENU]                       61063589
[STRING_MENU]                    61143268
[FONT_MENU]                      61152586
[MOUSE_ANIM_MENU]                61153566
<a href="./Menu">[MENU_INFO]</a>                      61153718
<a href="./Campaign">[CAMPAIGN]</a>                       61241482
<a href="./Credits">[CREDITS_INFO]</a>                   113614179
<a href="./Infotipo">[INFOTIPO]</a>                       113622304
<a href="./Pict">[PICT_INIT]</a>                      113971525
<a href="./Pict">[PICT_MAIN_640]</a>                  114607241
<a href="./Pict">[PICT_MAIN_800]</a>                  115690089
<a href="./Pict">[PICT_MAIN_1024]</a>                 117386057
<a href="./Pict">[PICT_MULTI_640]</a>                 120161641
<a href="./Pict">[PICT_MULTI_800]</a>                 121244489
<a href="./Pict">[PICT_MULTI_1024]</a>                122940457
<a href="./Pict">[PICT_HUMAN_640]</a>                 125716041
<a href="./Pict">[PICT_HUMAN_800]</a>                 126798889
<a href="./Pict">[PICT_HUMAN_1024]</a>                128494857
<a href="./Pict">[PICT_ROBOT_640]</a>                 131270441
<a href="./Pict">[PICT_ROBOT_800]</a>                 132353289
<a href="./Pict">[PICT_ROBOT_1024]</a>                134049257
<a href="./Pict">[PICT_COOP_640]</a>                  136824841
<a href="./Pict">[PICT_COOP_800]</a>                  137907689
<a href="./Pict">[PICT_COOP_1024]</a>                 139603657
<a href="./Graph">[GRAPH_INT_ROB_640]</a>              142379241
[MAPA_CEL_ROB_640]               143852489
[MOUSE_ANIM_ROB_640]             143864108
[CONST_ROB_640]                  143866628
<a href="./Graph">[HOT_ROB_640]</a>                    143867832
[FONT_ROB_640]                   143980955
<a href="./Graph">[SIMBOLO_ROB_640]</a>                143982667
<a href="./Graph">[GRAPH_INT_ROB_800]</a>              143990708
[MAPA_CEL_ROB_800]               146019712
[MOUSE_ANIM_ROB_800]             146031331
[CONST_ROB_800]                  146033851
<a href="./Graph">[HOT_ROB_800]</a>                    146035055
[FONT_ROB_800]                   146148178
<a href="./Graph">[SIMBOLO_ROB_800]</a>                146149890
<a href="./Graph">[GRAPH_INT_ROB_1024]</a>             146157931
[MAPA_CEL_ROB_1024]              149248643
[MOUSE_ANIM_ROB_1024]            149260262
[CONST_ROB_1024]                 149262782
<a href="./Graph">[HOT_ROB_1024]</a>                   149263986
[FONT_ROB_1024]                  149377109
<a href="./Graph">[SIMBOLO_ROB_1024]</a>               149378821
<a href="./Graph">[GRAPH_INT_HUM_640]</a>              149386862
[MAPA_CEL_HUM_640]               150860648
[MOUSE_ANIM_HUM_640]             150872267
[CONST_HUM_640]                  150874787
<a href="./Graph">[HOT_HUM_640]</a>                    150875991
[FONT_HUM_640]                   150989114
<a href="./Graph">[SIMBOLO_HUM_640]</a>                150990826
<a href="./Graph">[GRAPH_INT_HUM_800]</a>              150998867
[MAPA_CEL_HUM_800]               153028816
[MOUSE_ANIM_HUM_800]             153040435
[CONST_HUM_800]                  153042955
<a href="./Graph">[HOT_HUM_800]</a>                    153044159
[FONT_HUM_800]                   153157282
<a href="./Graph">[SIMBOLO_HUM_800]</a>                153158994
<a href="./Graph">[GRAPH_INT_HUM_1024]</a>             153167035
[MAPA_CEL_HUM_1024]              156289098
[MOUSE_ANIM_HUM_1024]            156300717
[CONST_HUM_1024]                 156303237
<a href="./Graph">[HOT_HUM_1024]</a>                   156304441
[FONT_HUM_1024]                  156417564
<a href="./Graph">[SIMBOLO_HUM_1024]</a>               156419276
[MAPED_GRAPH]                    156427317
[MAPED_WINGRAPH]                 156642294
[MAPED_FONT]                     162449026
[MAPED_CONST]                    162450738
[MAPED_NEW_OPTIONS]              162450998
[MAPED_TRIG_INFO]                162464358
[MAPED_STRING]                   162516782
<a href="./Terrain">[TERRAIN_FOREST]</a>                 162536142
[MAPED_FOREST_DOODADS]           165330090
[MAPED_FOREST_INFO]              165345094
<a href="./Terrain">[TERRAIN_URBAN]</a>                  165365366
[MAPED_URBAN_DOODADS]            167238530
[MAPED_URBAN_INFO]               167251734
[RESEARCH_BUTTON]                167272006
<a href="./Research">[RESEARCH]</a>                       167280154
</pre>