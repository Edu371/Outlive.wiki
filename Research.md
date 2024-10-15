# [INFOTIPO]
EN: Contains research infos (name, description, price, time, required research)  
PT: Contém informações de pesquisa (nome, descrição, preço, tempo, pesquisas necessárias)

default offset: 167280154
### Header (4 bytes)
```
0-3: ammount (152) [98 00 00 00]
```
### Section (75 bytes)
```
0-3:   text1_offset
4-7:   text2_offset
8-11:  text3_offset
12-13: price
14-17: research_time (time in seconds multiplied by 5)
18-21: amount_of_required_research
22-41: required_research_ids (1 bytes per id) (only the amount is used the rest is random garbage)
42-43: Unknown
44-47: upgraded_value (only in some cases)
48:    type (0=building, 1=unit, 2=hability, 3=building upgrade, 4=unit upgrade, 5=espionage upgrade)
49:    race (0=human, 1=robot)
50-53: amount_of_related_ids
54-74: related_ids (infotipo_id) (2 bytes per id) (only the amount is used the rest is random garbage)
```
### Texts (36130 bytes)
```
0-3:     text_size (36126)
4:36129: texts
```
