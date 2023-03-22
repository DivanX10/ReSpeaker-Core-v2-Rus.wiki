Для того, чтобы отформатировать SD карту в формат EXT4, сперва нужно узнать имя SD карты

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

Например SD карта именуется так
```
mmcblk0      179:0   0  29.7G  0 disk
├─mmcblk0p1  179:1   0  100M  0 part
└─mmcblk0p2  179:2   0  3.2G  0 part
```

Значит, зная имя SD карты подготавливаем и форматируем ее в формат EXT4
```
sudo parted -s /dev/mmcblk0 mklabel gpt
sudo parted -s /dev/mmcblk0 mkpart primary ext4 2 100%
sudo parted -s /dev/mmcblk0 align-check optimal 1
sudo mkfs.ext4 /dev/mmcblk0
```
