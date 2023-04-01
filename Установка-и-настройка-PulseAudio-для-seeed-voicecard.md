
После обновления Debian 9 на Debian 10 у нас может перестать работать звуковая карта. Микрофон работает, а звука из динамика нет. Для устранения проблемы можно прибегнуть к двум вариантам:

1) Настроить как описано в документации ниже. Этот способ не дает 100% гарантии, что заработает. У меня иногда то удавалось заставить работать звуцковую карту, то нет, так что 50 на 50.
2) [Этот способ с полной заменой файлов и вариант рабочий](https://github.com/DivanX10/ReSpeaker-Core-v2-Rus/wiki/Debian-10.-Нет-звука)

### Установка драйвера с помощью скрипта
```
git clone https://github.com/respeaker/seeed-voicecard
cd seeed-voicecard
sudo ./ubuntu-prerequisite.sh
sudo reboot
```

### Настройка PulseAudio для seeed-voicecard
Если мы удалили PulseAudio или по какой-то причине настройки PulseAudio для seeed-voicecard сбиты или стерты, то ниже настройки помогут восстановить работу аудиокарты

1. Установим PulseAudio
```
sudo apt install -y pulseaudio
```

> У вас предварительно должен быть загружен дистрибутив `seeed-voicecard-master`

Перейти в домашний каталог пользователя и загрузить файл можно командой

```
cd && git clone https://github.com/respeaker/seeed-voicecard
```

2. Скопируем профиль seeed-voicecard для PulseAudio

```
sudo cp ~/seeed-voicecard/pulseaudio/pulse_config_6mic/seeed-voicecard.conf /usr/share/pulseaudio/alsa-mixer/profile-sets/seeed-voicecard.conf
```

3. Добавим seeed8micvoicec в правило `udev`

> Во время запуска системы, при обнаружении карты "seeed8micvoicec", в базе данных udev будет установлена переменная PULSE_PROFILE_SET, и PulseAudio будет вынуждена использовать "seeed-voicecard-8mic.conf".

```
sudo cp ~/seeed-voicecard/pulseaudio/91-seeedvoicecard.rules /etc/udev/rules.d/91-seeedvoicecard.rules
```

4. Отредактируем правило `udev`
> Во время запуска системы, при обнаружении карты "seeed8micvoicec", в базе данных udev будет установлена переменная PULSE_PROFILE_SET, и PulseAudio будет вынуждена использовать "seeed-voicecard.conf".

Открываем файл 90-pulseaudio.rules
```
sudo nano /lib/udev/rules.d/90-pulseaudio.rules
```

Находим 87 строку, а именно # Lenovo 3000 Y410, эта строчка как раз перед GOTO="pulseaudio_end" и добавляем
```
#Seeed Voicecard
ATTR{id}=="seeed8micvoicec",ATTR{number}=="0",ENV{PULSE_PROFILE_SET}="seeed-voicecard.conf"
```

Должно выглядеть так
```
ATTR{id}=="seeed8micvoicec",ATTR{number}=="0",ENV{PULSE_PROFILE_SET}="seeed-voicecard.conf"

```

![image](https://user-images.githubusercontent.com/64090632/228887029-583dc123-7bbf-4165-8ff9-249e684b5329.png)



> Udevadm info начинается с устройства, указанного в devpath, а затем проходит вверх по цепочке родительских устройств. Он выводит для каждого
> найденного устройства все возможные атрибуты в формате ключа правил udev. Правило для сопоставления может быть составлено на основе атрибутов устройства и атрибутов одного родительского устройства.

Посмотрим атрибуты найденного устройства в формате ключа правил udev
```
udevadm info -a -p /sys/class/sound/card0/
```

![image](https://user-images.githubusercontent.com/64090632/227382221-a427bc2b-e247-465b-8d7f-5b2e5787f9b1.png)



5. Скопируем с заменой файлы config `default.pa` and `daemon.conf`
```
sudo cp ~/seeed-voicecard/pulseaudio/pulse_config_6mic/default.pa /etc/pulse/
sudo cp ~/seeed-voicecard/pulseaudio/pulse_config_6mic/daemon.conf /etc/pulse/
```

6. Перезагружаем
```
sudo reboot
```

7. Запустим PulseAudio

```
pulseaudio -k && pulseaudio --start
```

8. Проверим настройки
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


### Источники
* [Драйвера для работы звуковой карты seeed-8mic-voicecard](https://github.com/respeaker/seeed-voicecard)
* [Troubleshooting tips audio](https://github.com/respeaker/respeakerd#3-troubleshooting-tips)
* [Writing pulseaudio profiles](https://www.freedesktop.org/wiki/Software/PulseAudio/Backends/ALSA/Profiles/)
