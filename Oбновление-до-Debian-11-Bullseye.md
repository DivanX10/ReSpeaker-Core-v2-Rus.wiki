> Перед тем как обновиться до Debian 11, обязательно на Debian 9 ставим [Pixel Ring](https://github.com/DivanX10/ReSpeaker-Core-v2-Rus/wiki/Установка-Pixel-Ring-(RGB-светодиодное-кольцо-на-плате)) для управления светодиодами и [ReSpeaker button](https://github.com/DivanX10/ReSpeaker-Core-v2-Rus/wiki/Как-использовать-кнопку-на-плате) чтобы это это работало Debian 11

> Обязательно сохраняем все настройки. Во время обновления, когда у нас спросят что делать с настройками, то выбираем N. Если выберем замену, буква Y, то все настройки перезапишутся и мы потеряем доступ к ReSpeaker Core v2.0

Проверим текущую версию Debian
```
lsb_release -a
```

Выполним обновление всех доступных к обновлению пакетов из репозиториев Stretch
```
apt update && sudo apt upgrade -y
```

Подключаем репозитории Debian 11 и обновляем пакеты. В файле /etc/apt/sources.list отключим стандартные репозитории Debian 9 (закомментируем строки) и подключим репозитории Debian 11: Как подключить стандартные репозитории Debian 11 Bullseye

Сотрем все ссылки в sources.list
```
echo -n > /etc/apt/sources.list
```

Откроем sources.list и добавим новые ссылки
```
nano /etc/apt/sources.list
```

Меняем ссылки с
```
deb http://deb.debian.org/debian stretch main contrib non-free
#deb-src http://deb.debian.org/debian stretch main contrib non-free

deb http://deb.debian.org/debian stretch-updates main contrib non-free
#deb-src http://deb.debian.org/debian stretch-updates main contrib non-free

deb http://deb.debian.org/debian-security stretch/updates main contrib non-free
#deb-src http://deb.debian.org/debian-security stretch/updates main contrib non-free

#deb http://deb.debian.org/debian stretch-backports main contrib non-free
##deb-src http://deb.debian.org/debian stretch-backports main contrib non-free

deb [arch=armhf] http://respeaker.seeed.io/deb stretch main
#deb-src [arch=armhf] http://respeaker.seeed.io/deb stretch main
```


на
```
deb http://deb.debian.org/debian bullseye main contrib non-free
deb http://deb.debian.org/debian bullseye-updates main contrib non-free
deb http://deb.debian.org/debian bullseye-backports main contrib non-free
deb http://security.debian.org/debian-security/ bullseye-security main contrib non-free
```

Обновим кеш менеджера пакетов и выполним первичное обновление пакетов
```
apt-get update && apt-get upgrade -y && apt-get autoremove -y
```

Обновляем систему до Debian 11. После успешной первичной установки пакетов из репозиториев Debian 11 выполняем полное окончательное обновление системы, в ходе которого будет обновлено и ядро Linux, поставляемое с новой версией Debian
```
apt-get dist-upgrade -y
```
После успешного окончания установки всей пакетной базы новой версии удаляем устаревшие файлы неиспользуемых пакетов
```
apt-get autoremove -y
```

Проверяем версию ОС
```
lsb_release -a
```

Перезагружаем Debian
```
sudo reboot
```
