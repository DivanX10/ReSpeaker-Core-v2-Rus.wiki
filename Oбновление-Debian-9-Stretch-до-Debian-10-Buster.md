> Обязательно сохраняем все настройки. Во время обновления, когда у нас спросят что делать с настройками, то выбираем N. Если выберем замену, буква Y, то все настройки перезапишутся и мы потеряем доступ к ReSpeaker Core v2.0

Проверим текущую версию Debian
```
lsb_release -a
```

Выполним обновление всех доступных к обновлению пакетов из репозиториев Stretch
```
apt update && sudo apt upgrade -y && sudo apt autoremove -y
```

Подключаем репозитории Debian 10 и обновляем пакеты. В файле /etc/apt/sources.list отключим стандартные репозитории Debian 9 (закомментируем строки) и подключим репозитории Debian 10: Как подключить стандартные репозитории Debian 10 Buster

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
deb http://deb.debian.org/debian buster main contrib non-free
deb http://deb.debian.org/debian buster-updates main contrib non-free
deb http://deb.debian.org/debian-security buster/updates main contrib non-free
deb http://deb.debian.org/debian buster-backports main contrib non-free
```

Обновим кеш менеджера пакетов и выполним первичное обновление пакетов
```
apt-get update && apt-get upgrade -y
```

Обновляем систему до Debian 10
После успешной первичной установки пакетов из репозиториев Debian 10 выполняем полное окончательное обновление системы, в ходе которого будет обновлено и ядро Linux, поставляемое с новой версией Debian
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
