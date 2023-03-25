
После обновления Debian 9 на Debian 10 у нас может перестать работать звуковая карта. Микрофон работает, а звука из динамика нет. Для устранения проблемы, необходимо установить звуковой драйвер. Установка драйвера для работы звуковой карты seeed-8mic-voicecard по [официальной документации](https://github.com/respeaker/seeed-voicecard)

### Установка драйвера с помощью скрипта
```
git clone https://github.com/respeaker/seeed-voicecard
cd seeed-voicecard
sudo ./install.sh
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
sudo cp ~/seeed-voicecard/pulseaudio/pulse_config_6mic/seeed-voicecard.conf /usr/share/pulseaudio/alsa-mixer/profile-sets/seeed-voicecard-8mic.conf
```

3. Добавим seeed8micvoicec в правило `udev`

> Во время запуска системы, при обнаружении карты "seeed8micvoicec", в базе данных udev будет установлена переменная PULSE_PROFILE_SET, и PulseAudio будет вынуждена использовать "seeed-voicecard-8mic.conf".

```
sudo cp ~/seeed-voicecard/pulseaudio/91-seeedvoicecard.rules /etc/udev/rules.d/91-seeedvoicecard.rules
```

2. Создадим профиль для pulse
```
sudo cp ~/seeed-voicecard/pulseaudio/pulse_config_6mic/seeed-voicecard.conf /usr/share/pulseaudio/alsa-mixer/profile-sets/
```

3. Отредактируем правило `udev`
> Во время запуска системы, при обнаружении карты "seeed8micvoicec", в базе данных udev будет установлена переменная PULSE_PROFILE_SET, и PulseAudio будет вынуждена использовать "seeed-voicecard.conf".

Открываем файл 90-pulseaudio.rules
```
sudo nano /lib/udev/rules.d/90-pulseaudio.rules
```

Находим 87 строку, а именно # Lenovo 3000 Y410, эта строчка как раз перед GOTO="pulseaudio_end" и добавляем
```
#Seeed Voicecard
ATTR{id}=="seeed8micvoicec",ATTR{number}=="1",ENV{PULSE_PROFILE_SET}="seeed-voicecard.conf"
```

Должно выглядеть так
```
ATTR{id}=="seeed8micvoicec",ATTR{number}=="1",ENV{PULSE_PROFILE_SET}="seeed-voicecard.conf"
```
![image](https://user-images.githubusercontent.com/64090632/227381915-db14f261-f629-4576-a7f3-1c221fdbe6ef.png)


> Udevadm info начинается с устройства, указанного в devpath, а затем проходит вверх по цепочке родительских устройств. Он выводит для каждого
> найденного устройства все возможные атрибуты в формате ключа правил udev. Правило для сопоставления может быть составлено на основе атрибутов устройства и атрибутов одного родительского устройства.

Посмотрим атрибуты найденного устройства в формате ключа правил udev
```
udevadm info -a -p /sys/class/sound/card0/
```

![image](https://user-images.githubusercontent.com/64090632/227382221-a427bc2b-e247-465b-8d7f-5b2e5787f9b1.png)



4. Скопируем с заменой файлы config `default.pa` and `daemon.conf`
```
sudo cp ~/seeed-voicecard/pulseaudio/pulse_config_6mic/default.pa /etc/pulse/
sudo cp ~/seeed-voicecard/pulseaudio/pulse_config_6mic/daemon.conf /etc/pulse/
```

5. Перезагружаем
```
sudo reboot
```

6. Запустим PulseAudio

```
pulseaudio -k && pulseaudio --start
```

7. Проверим настройки
```
sudo pactl info
```
![image](https://user-images.githubusercontent.com/64090632/227382713-6259c74b-f813-42a2-9149-066951c8a1e6.png)



### Источники
* [seeed-voicecard](https://github.com/respeaker/seeed-voicecard)
* [Troubleshooting tips audio](https://github.com/respeaker/respeakerd#3-troubleshooting-tips)
* [Writing pulseaudio profiles](https://www.freedesktop.org/wiki/Software/PulseAudio/Backends/ALSA/Profiles/)
