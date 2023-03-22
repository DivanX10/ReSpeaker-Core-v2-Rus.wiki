После обновления Debian 9 на Debian 10 у нас может перестать работать звуковая карта. Микрофон работает, а звука из динамика нет. Для устранения проблемы, необходимо установить звуковой драйвер. Установка драйвера для работы звуковой карты seeed-8mic-voicecard по [официальной документации](https://github.com/respeaker/seeed-voicecard)

Делаем все точно также как в оф.инструкции, но за исключением, что нужно запустить `sudo ./ubuntu-prerequisite.sh`
```
git clone https://github.com/respeaker/seeed-voicecard
cd seeed-voicecard
sudo ./ubuntu-prerequisite.sh
sudo reboot
```
