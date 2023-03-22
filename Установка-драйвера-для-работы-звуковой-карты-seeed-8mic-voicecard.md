Если по какой-то причине у нас не работает звуковая карта или слышны из динамик хриплые звуки или треск, то необходимо установить драйвер для звуковой карты

Установка драйвера для работы звуковой карты seeed-8mic-voicecard по [официальной документации](https://github.com/respeaker/seeed-voicecard)

Делаем все точно также как в оф.инструкции, но за исключением, что нужно запустить `sudo ./ubuntu-prerequisite.sh`
```
git clone https://github.com/respeaker/seeed-voicecard
cd seeed-voicecard
sudo ./ubuntu-prerequisite.sh
sudo reboot
```
