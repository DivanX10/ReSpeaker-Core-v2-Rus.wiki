После обновления с Debian 9 на Debian 10 можно столкнуться с тем, что не будет работать звук. Микрофон работает, а звук нет. 


Если звук работает, то при выводе команды pactl info, у нас должна отображаться звуковая карта
```
pactl info
```


Когда звуковая карта работает, то будет `Default Sink: alsa_output.platform-sound_0.seeed-2ch`
```
Server String: /run/user/1000/pulse/native
Library Protocol Version: 33
Server Protocol Version: 33
Is Local: yes
Client Index: 8
Tile Size: 65496
User Name: respeaker
Host Name: v2
Server Name: pulseaudio
Server Version: 13.0
Default Sample Specification: s16le 2ch 48000Hz
Default Channel Map: front-left,front-right
Default Sink: alsa_output.platform-sound_0.seeed-2ch
Default Source: alsa_input.platform-sound_0.seeed-8ch
Cookie: e577:8e7e
```

Если звуковая карта не работает, то в строке Default Sink: будет null.auto

Для того, чтобы исправить это, скачайте к себе архив [Debian 9. Audio.zip](https://github.com/DivanX10/ReSpeaker-Core-v2-Rus/blob/main/files/Debian%209.%20Audio.zip), а после в Debian 10, на ReSpeaker удалите все папки аналогично тем, что находится в архиве. После этого копируем файлы из архива в Debian 10 и перезагружаемся. Звуковая карта должна появиться
