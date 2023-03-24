> Важно! Если Debian стоит на внутреннем носителе eMMC, то встроенного размера eMMC не хватит для контейнеров, поэтому необходимо перенести Docker на внешний носитель SD карту. Читаем [Установка Docker на ReSpeaker Core v2 на внешний носитель SD карта](https://github.com/DivanX10/ReSpeaker-Core-v2-Rus/wiki/Установка-Docker-на-ReSpeaker-Core-v2-на-внешний-носитель-SD-карта). Если Debian стоит на внешнем носителе SD карта, то ставим Docker по этой документации

### Установка Docker

Подготовка
```
sudo apt-get update && apt-get install -y apt-transport-https ca-certificates curl gnupg2 lsb-release software-properties-common
curl -fsSL https://download.docker.com/linux/raspbian/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=armhf] https://download.docker.com/linux/raspbian  $(lsb_release -cs)  stable"
```

Установим пакет docker-ce
```
sudo apt-get update && apt-get install -y docker-ce
```

Добавим текущего пользователя в группу docker
```
sudo groupadd docker
sudo usermod -aG docker $USER
```

Настроим docker на использование драйвера файловой системы overlay 2.
> Если нужно включить экспериментальный режим, то в строчке experimental указываем `true`. По умолчанию экспериментальный режим выключен `false`. Это может понадобиться для установки [Rhasspy](https://rhasspy.readthedocs.io/en/latest/installation/#docker) в docker

Открываем daemon.json
```
sudo nano /etc/docker/daemon.json
```

Добавляем запись в daemon.json
```
{
  "storage-driver": "overlay2",
  "experimental": false
}
```

Включим docker для запуска при загрузке
```
sudo systemctl enable docker
```

Проверим статус docker
```
sudo systemctl status docker
```

Если docker не запущен, то запускаем командой
```
sudo systemctl start docker
```

### Справочная информация

Увидеть статус экспериментального режима можно командой

```
docker info
```

![image](https://user-images.githubusercontent.com/64090632/227395507-efa10557-8549-43c2-8f31-2daaef52c063.png)



При желании можно установить Portainer
```
docker run -d -p 8000:8000 -p 9000:9000 --name=portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer
```