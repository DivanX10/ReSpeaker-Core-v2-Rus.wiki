

<details>
  <summary>Если установлен образ от respeaker, то делаем по этому варианту</summary>
  

Когда ставим образ на SD карту Debian [отсюда](http://respeaker.seeed.io/images/respeakerv2/debian/20180801/), то по умолчанию корневому разделу присваивается 4 гб места, а так как мы ставим Debian на SD карту большего размера, чем 4гб, то встает необходимость увеличения места 

Вывести список разделов
```
df -hT
```

Вывести список дисков
```
fdisk -l
```

Выдает древовидный вывод, включающий все блочные устройства, подключенные к операционной системе
```
lsblk
```

Находим наш загрузочный раздел, примерно выглядит вот так. Зная, что SD карта имеет объем 32гб, а системе выделено 4гб места, то нужно увеличить место

![image](https://user-images.githubusercontent.com/64090632/226906616-71375064-b8a9-4f50-b6c3-fdad805790d0.png)


Изменить размер
```
sudo cfdisk /dev/mmcblk0
```
![image](https://user-images.githubusercontent.com/64090632/226906659-25cdde30-f532-41e4-b598-df3f23aceff5.png)

Перезагружаем
```
sudo systemctl reboot
```

После перезагрузки у корневого раздела должен увеличиться размер

![image](https://user-images.githubusercontent.com/64090632/226906698-ad0355a5-4a38-4504-a3cb-f335a299479c.png)
  
</details>


<details>
  <summary>Если собрали свою сборку</summary>
  

Когда ставим свой собранный образ на SD карту то способ увеличения размера файловой системы отличается от варианта, если мы бы поставили образа от respeaker, которые находятся [здесь](http://respeaker.seeed.io/images/respeakerv2/debian/20180801/). 

* df -hT - вывести список разделов и файловых систем
* lsblk - вывести список блочных устройств
* resize2fs /dev/mmcblk0p2 - увеличить размер файловой системы EXT4 на логическом томе

df -hT - выводим список разделов и файловых систем и смотрим текущий размер раздела. В моем случае Debian стоит на SD карте и имеет раздел `/dev/mmcblk0p2`
![image](https://user-images.githubusercontent.com/64090632/229351801-504aeef9-29a1-4fb9-9ea0-0cf01a6541d6.png)


Зная нужный раздел, откроем утилиту для работы с дисковым пространством
```
sudo cfdisk /dev/mmcblk0
```

Вид до того как изменим расширим раздел. Изначально нам доступно 3.2G, хотя на самом деле размер SD карты имеет 32G

![image](https://user-images.githubusercontent.com/64090632/229352142-2269b25c-c880-4b8d-a1f7-c8176a027de5.png)

Изменим размер раздела /dev/mmcblk0p2

![image](https://user-images.githubusercontent.com/64090632/229352210-10367a82-c4c7-467a-bb7a-1c478c796d67.png)

Размер указывать не надо, он сам предлагается системой. Я выбрал весь размер как есть и нажал на enter

![image](https://user-images.githubusercontent.com/64090632/229352223-a725c895-99ef-4f75-a47d-e94667ecfe65.png)

Сохраняем изменение раздела, выбрав Write

![image](https://user-images.githubusercontent.com/64090632/229352255-9dc795e3-746a-4fdb-9e18-b3c99b5aad3c.png)

Подтверждаем наши намерения, набрав yes

![image](https://user-images.githubusercontent.com/64090632/229352277-f789d6c2-bdaf-4a50-bcab-6cf77c34cd3a.png)

Выходим из fdisk выбрав Quit

![image](https://user-images.githubusercontent.com/64090632/229352290-87bdd429-3b54-4fa4-aaa2-847fff386afe.png)


Выводим список разделов для проверки изменения размера и как видим, размер у /dev/mmcblk0p2 остался прежним
```
df -hT
```

Теперь меняем размер командой
``` 
sudo resize2fs /dev/mmcblk0p2
```

Теперь размер изменился и системе стало доступно 30G

![image](https://user-images.githubusercontent.com/64090632/229352373-9770798a-7c1e-4e9f-94e6-76c0c2dd809c.png)


После изменении настроек, перезагружаем систему
```
sudo systemctl reboot
```

</details>

