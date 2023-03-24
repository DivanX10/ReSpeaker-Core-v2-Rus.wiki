При желании можно создать свой пользовательский SSH баннер в качестве приветствия. Создаем скрипт для установки пользовательского SSH баннера

![image](https://user-images.githubusercontent.com/64090632/227387093-cb8e4ccd-2267-4486-aca2-d16212e02e7b.png)

Заходим под пользователем root
```
su root
```

Создаем файлик-скрипт
```
nano ~/sshmybanner.sh
```

Вставляем код

```
#!/bin/bash
cd
sudo wget https://github.com/HydrexHD/SSH-Banner-Linux/archive/master.zip
sudo unzip master.zip
sudo mkdir - p /etc/update-motd.d /etc/update-motd.d-back /etc/init.d/Bootcount &&
cd SSH-Banner-Linux-master
sudo mv /etc/update-motd.d /etc/update-motd.d-back
cd
sudo cp -R SSH-Banner-Linux-master/update-motd.d/ /etc/ && sudo cp -R SSH-Banner-Linux-master/SSH-Banner/ /etc/
cd SSH-Banner-Linux-master/init.d && sudo cp Bootcount /etc/init.d/
cd
cd SSH-Banner-Linux-master/bin && sudo cp Bootcount.sh /usr/local/bin/
cd
sudo chmod 755 /etc/init.d/Bootcount && sudo chmod 755 /usr/local/bin/Bootcount.sh && sudo chmod +x /etc/update-motd.d/10-ssh-banner
sudo update-rc.d Bootcount defaults
cat /dev/null > /etc/motd
echo "The banner is installed"
```

Присвоим права на запуск скрипта
```
chmod +x ~/sshmybanner.sh
```

Запустим скрипт, после чего будет произведена установка SSH баннера. Перезапускаем консоль и любуемся новым видом
```
sh ~/sshmybanner.sh
```