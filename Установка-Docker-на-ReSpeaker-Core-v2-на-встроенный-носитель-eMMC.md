Подготовка
```
sudo apt-get update
sudo apt-get install apt-transport-https ca-certificates curl gnupg2 lsb-release software-properties-common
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

При желании можно установить Portainer
```
docker run -d -p 8000:8000 -p 9000:9000 --name=portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer
```