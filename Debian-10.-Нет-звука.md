
> Это еще один вариант, если вариант "[Установка и настройка PulseAudio для seeed voicecard](https://github.com/DivanX10/ReSpeaker-Core-v2-Rus/wiki/%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-%D0%B8-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-PulseAudio-%D0%B4%D0%BB%D1%8F-seeed-voicecard)" не помог. После обновления с Debian 9 на Debian 10 можно столкнуться с тем, что не будет работать звук. Микрофон работает, а звук нет. 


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

Если звуковая карта не работает, то в строке Default Sink: будет auto_null

![image](https://user-images.githubusercontent.com/64090632/228646407-125c6412-8d4a-4773-9e09-113d3184b038.png)



Для того, чтобы исправить это, скачайте к себе архив [Debian 9. Audio.zip](https://github.com/DivanX10/ReSpeaker-Core-v2-Rus/blob/main/files/Debian%209.%20Audio.zip), а после в Debian 10, на ReSpeaker удалите все папки аналогично тем, что находится в архиве. После этого копируем файлы из архива в Debian 10 и перезагружаемся. Звуковая карта должна появиться
