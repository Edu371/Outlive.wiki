**This Wiki is available in English and Portuguese**  
**Essa Wiki está disponível em Inglês e Português**

>Note: Those Scripts are made to version 1.01  
Obs: Esses Scripts foram feitos para versão 1.01

# Outlive
**English:**  
Outlive is a real-time strategy video game developed and produced by Brazilian studio Continuum Entertainment. It is a mission-based real-time strategy game where the player controls either the human military or robot forces and attempts to eliminate all opposing forces. It was initially released in 2000 in Brazil (2001 globally)  
**Português:**  
Outlive é um jogo de Estratégia em tempo real desenvolvido e produzido pelo estúdio Brasileiro Continuum Entertainment. É um jogo de estratégia em tempo real baseado em missões onde o jogador controla as forças militares humanas ou de robôs e tenta eliminar todas as forças opostas. Foi lançado em 2000 no Brasil (2001 internacionalmente)

## Downloads
* [**Scripts**](../tree/main/Scripts)  
* [Extracted](../tree/main/Extracted)  
* [Extracted (Google Drive)](https://drive.google.com/drive/folders/10FfINiTMoqQ8j96Jn5pIPfOoQ4C8tOPx?usp=share_link)

## File Formats
* [PAF Video Technology](https://github.com/Edu371/Outlive/wiki/PAF)
* [Outlive Map File](./Map)

## Files
* [Outlive.dat](https://github.com/Edu371/Outlive/wiki/Outlive.dat)
* [music.dat](https://github.com/Edu371/Outlive/wiki/music.dat)
* [Menu00.paf](https://github.com/Edu371/Outlive/wiki/Menu00.paf)
* [Menu01.paf](https://github.com/Edu371/Outlive/wiki/Menu01.paf)
* [Menu02.paf](https://github.com/Edu371/Outlive/wiki/Menu02.paf)
* [Anim00.paf](https://github.com/Edu371/Outlive/wiki/Anim00.paf)
* [Anim01.paf](https://github.com/Edu371/Outlive/wiki/Anim01.paf)
* [ANIM02.PAF](https://github.com/Edu371/Outlive/wiki/ANIM02.PAF)

## External Tools
* [HexEditor](https://hexed.it/)
* [RawPixelsViewer](https://vic4key.github.io/rawpixels_net/)
* [FFmpeg](https://ffmpeg.org/)
* [Audacity](https://www.audacityteam.org/)

### FFmpeg Commands
Convert Video to images:  
`ffmpeg.exe -i video_name.mp4 -vf scale=640:300 -start_number 0 -r 15 frames/%04d.png`  

Convert to Audio 16-bit 22050hz:  
`ffmpeg.exe -i INPUT_FILE -acodec pcm_s16le -ac 1 -ar 22050 audio.wav`