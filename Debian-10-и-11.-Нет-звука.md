
После обновления с Debian 9 на Debian 10/11 можно столкнуться с тем, что не будет работать звук. Микрофон работает, а звука на динамике нет. 


Когда звук работает, то при выводе команды pactl info, у нас должна отображаться звуковая карта `Default Sink: alsa_output.platform-sound_0.seeed-2ch`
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



Для того, чтобы исправить это, открываем файл 90-pulseaudio.rules

```
sudo nano /lib/udev/rules.d/90-pulseaudio.rules
```

Находим строку `# Lenovo 3000 Y410`, эта строчка как раз перед GOTO="pulseaudio_end" и добавляем
```
#Seeed Voicecard
ATTR{id}=="seeed8micvoicec",ATTR{number}=="0",ENV{PULSE_PROFILE_SET}="seeed-voicecard.conf"
```

Должно выглядеть так
```
ATTR{id}=="seeed8micvoicec",ATTR{number}=="0",ENV{PULSE_PROFILE_SET}="seeed-voicecard.conf"

```

![image](https://user-images.githubusercontent.com/64090632/228887029-583dc123-7bbf-4165-8ff9-249e684b5329.png)


Запустим PulseAudio от имени пользователя respeaker, не root

```
pulseaudio -k && pulseaudio --start
```

Перезагружаем
```
sudo reboot
```

Смотрим, появилась ли звуковая карта `Default Sink: alsa_output.platform-sound_0.seeed-2ch`
```
sudo pactl info
```
![image](https://user-images.githubusercontent.com/64090632/227382713-6259c74b-f813-42a2-9149-066951c8a1e6.png)


### Проверка работы микрофона
> Проверять запись через микрофон, это рекомендуемая мера для того, чтобы понимать как работает запись нашего устройства ReSpeaker Core v2.0. После установки образа запись речи чистая, без шумов. Можно слышать одинаковую чистую речь если находиться от 10 см до 5 м и в это время говорить, то запись будет ровной, чистой и без шумов. Во время запуска Rhasspy в Docker сбиваются настройки микрофона и запись уже не чистая и присутствуют шумы. Пока пытаюсь найти причину как это исправить.

От пользователя respeaker запускаем запись речи и говорим в микрофон сколько нам душе угодно. Чтобы прервать запись, нажимаем `CTRL+C`

Запускаем запись в 6 канальном режиме(6 микрофонов - 6 каналов)
```
arecord -v -f S16_LE -c 6 -r 16000 audio-6ch-16bit-16k.wav
```

Прослушать запись
```
aplay audio-6ch-16bit-16k.wav
```
