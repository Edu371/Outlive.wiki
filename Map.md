# Outlive Map File

### Header (3776 bytes)
```
0-3: Magic     ("OM") [4F 4D 00 00]
4-7: Unknown
8-11: Size     (Total)
12-15: Header_size (3776) [C0 0E 00 00]
16-19: Empty
20-23: Width
24-27: Height
28-31: Teams Amount
32-35: Objects Amount
36-39: Especial Effects Amount (Especial Objects)
40-43: Has Password (0 = No, 1 = Yes)
44-47: initial Text Background Image (FFFFFFFF if disabled)
48-51: initial Text Background Image (FFFFFFFF if disabled)
52: Tela de Créditos após a animação final
53: Protected (0 = No, 1 = Yes) (Campaign Maps are Protected)
54-57: Size (Without Audio) (Audio Offset)
58-73: Unknown
74-77: Version ("1.00")
78-79: Empty
80-111: Initial Animation
112-143: Final Animation
144-175: Final Animation
176-207: Title (Unused)
208-239: Title
240-431: Description
432-447: Password Encrypted
448-1983: Initial Text
1984-3519: Final Text
3520-3583: Initial Audio
3584-3647: Final Audio
3648-3651: Máximo de Abomináveis
3652-3655: Taxa de Criação de Abomináveis
3656-3659: Nível de Revolta de Abomináveis
3660-3663: Velocidade de Atualização do Mercado
3664-3667: Máximo de unidades a venda
3668-3671: Taxa de Surgimento no Mercado (Construtor)
3672-3675: Taxa de Surgimento no Mercado (Coletor)
3676-3679: Taxa de Surgimento no Mercado (Explorador)
3680-3683: Taxa de Surgimento no Mercado (Dominador)
3684-3687: Taxa de Surgimento no Mercado (Lança-Mísseis)
3688-3691: Taxa de Surgimento no Mercado (Lança-Chamas)
3692-3695: Taxa de Surgimento no Mercado (Tanque)
3696-3699: Taxa de Surgimento no Mercado (Tanque Pesado)
3700-3703: Taxa de Surgimento no Mercado (Transportador)
3704-3707: Taxa de Surgimento no Mercado (Helicóptero)
3708-3711: Taxa de Surgimento no Mercado (Caça)
3712-3775: Empty
```
### Player (2188 bytes)
```
0-3: Tipo (0=Player, 1=Bot)
4-7: Raça (0=Humano, 1=Robô)
8-11: Cor
12-15: Unknown (Igual a cor)
16-19: Créditos Iniciais
20-23: Posição inicial x
24-27: Posição inicial y
28-31: Unknown
32-35: Jogador Oculto (0=oculto, 1=normal)
36-67: Unknown
68-75: Diplomacia (1 byte por player, 0=Inimigo, 1=Neutro, 2=Aliado)
76-331: Pesquisas (1 byte por pesquisa, 0=Não Pesquisada, 1=Pesquisada, FF=Desativada)
332-1867: Introdução
1868-2059: Objetivos
2060-2123: Som de Introdução
2124-2187: Nome do Jogador
```
### Terrain ((Width * Height * 2) bytes)
### Heróis (544 bytes) (8 Heróis)
offset = 3776 + (2188 * Player_count) + Terrain_size
```
Herói (68 bytes)
    0-27: Nome
    28-29: Dano1
    30-31: Dano2
    32-33: Unit_id (Real Unit Id = Objects_Amount - Unit_id)
    34-35: Vida
    36: Cor
    37: Blindagem
    38: Raio de Tiro
    39: Raio de Visão
    40: ícone (Maxwell = 56)
    41-48: SoundSet1 (8 sons, 1 byte cada) (some 306 para obter o id do som) (interação)
    49-56: SoundSet2 (8 sons, 1 byte cada) (some 306 para obter o id do som) (movimentação)
    57-64: SoundSet3 (8 sons, 1 byte cada) (some 306 para obter o id do som) (ataque)
    65: SoundSet1_amount
    66: SoundSet2_amount
    67: SoundSet3_amount
```
### Units/Buildings (Objects_Amount * 18 bytes)
offset = 3776 + (2188 * Player_count) + Terrain_size + 544
```
Unit (18 bytes)
    0: Player (8 = environment)
    1-2: infotipo_id
    3: X
    4: Y
    5-6: HP
    7-8: SP
    9-10: Purity
    11-12: UNKNOWN
    13-14: Type (0 = Uranium, 1 = Iron)
    15-16: UNKNOWN
    17: Hero-Group (4 most significant bits for Hero, 4 least for Group)
```
### Audio
```
0-3: Audio Amount
Audio Header (184 bytes)
    0-43: WAV Header
    44-171: Empty
    172-175: Unknown
    176-179: Size
    180-183: Offset 
```