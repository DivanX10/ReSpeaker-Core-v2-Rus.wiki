Если ранее Docker был установлен на встроенный носитель eMMC и встала необходимость перенести Docker на внешний носитель SD карту, то можем перенести согласно этой инструкции

Сперва нам необходимо узнать имя своего носителя

Вывести список разделов
```
df -h
```

Вывести список дисков
```
fdisk -l
```

Выдает древовидный вывод, включающий все блочные устройства, подключенные к операционной системе
```
lsblk
```

Подготовим SD карту для переноса docker на SD карту. Предварительно отформатируйте SD карту в Windows в любой формат, чтобы ReSpeaker Core v2 увидел SD карту 

Примечание! /dev/mmcblk0 это имя моей SD карты, у вас SD карта может именоваться по другому

```
sudo parted -s /dev/mmcblk0 mklabel gpt
sudo parted -s /dev/mmcblk0 mkpart primary ext4 2 100%
sudo parted -s /dev/mmcblk0 align-check optimal 1
sudo mkfs.ext4 /dev/mmcblk0
```
После этого нужно настроить автоматическое монтирование диска. Читать "Автоматическое монтирование SD card"

По умолчанию контейнеры и образы для docker лежат в /var/lib/docker. Если необходимо изменить расположение, то необходимо сделать следующие манипуляции

Для начала проверим где расположена директория для образов и контейнеров
```
docker info |grep "Root Dir"
```

У меня это /var/lib/docker. Остановим службу docker
```
sudo systemctl stop docker
```

Скопируем директорию в новое расположение. Например в /mnt/docker
```
cp -rp /var/lib/docker /mnt/sd/docker
```

Дождемся окончания копирования. Далее необходимо прописать этот путь в файле /etc/docker/daemon.json

Открываем daemon.json
```
nano /etc/docker/daemon.json
```

Добавляем запись в daemon.json
```
{
  "data-root": "/mnt/docker",
  "storage-driver": "overlay2"
}
```


Перезапустим службы
```
sudo systemctl daemon-reload 
sudo systemctl start docker
```

Проверяем, что директория действительно изменилась
```
docker info |grep "Root Dir"
```

Проверим, что контейнеры на месте
```
docker ps
```

После этого можно удалить директорию из которой переносили контейнеры
```
sudo rm -rf /var/lib/docker
```
