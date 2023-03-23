> Важно! Если Debian стоит на SD карте (установили образ на SD карту и запустили Debian с SD карты), то этот пункт пропускаем, так в нем нет необходимости. Этот вариант используем, если Debian стоит на внутреннем носителе eMMC

> Важно! Перед тем, как это сделать, сперва необходимо настроить автоматическое монтирование SD карты. Читаем [Автоматическое монтирование SD card](https://github.com/DivanX10/ReSpeaker-Core-v2-Rus/wiki/Автоматическое-монтирование-SD-card)


После того, как у нас настроено автоматическое монтирование SD карты, можно приступать к настройке Docker для запуска на SD карте
Docker перенос директории с образами и контейнерами на другой раздел

Подготовка
```
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gnupg2 lsb-release software-properties-common
curl -fsSL https://download.docker.com/linux/raspbian/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=armhf] https://download.docker.com/linux/raspbian  $(lsb_release -cs)  stable"
```

Установим пакет docker-ce
```
sudo apt-get update
sudo apt-get install docker-ce
```

Настроим docker на использование драйвера файловой системы overlay 2

Открываем daemon.json
```
sudo nano /etc/docker/daemon.json
```

Добавляем запись в daemon.json
```
{
  "data-root": "/mnt/sd/docker",
  "storage-driver": "overlay2"
}
```

Включим docker для запуска при загрузке
```
sudo systemctl enable docker
```

Перезапустим для запуска новой конфигурации
```
sudo systemctl restart docker
```

Добавим текущего пользователя в группу docker
```
sudo groupadd docker
sudo usermod -aG docker $USER
```

Теперь нужно проверить, где расположена директория для образов и контейнеров, после запуска путь должен быть `Docker Root Dir: /mnt/sd/docker`
```
docker info |grep "Root Dir"
```





