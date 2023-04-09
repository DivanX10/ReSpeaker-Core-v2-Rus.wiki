### Описание

Xrdp — это удаленный рабочмий стола Microsoft (RDP) с открытым исходным кодом, который позволяет управлять удаленной системой графически. С помощью RDP вы можете войти на удаленный компьютер и создать настоящий сеанс рабочего стола, как если бы вы вошли на локальный компьютер.


<details>
  <summary>Скриншоты</summary>
  

![image](https://user-images.githubusercontent.com/64090632/230789647-6570690e-208c-4e61-a18a-4cc933537a1f.png)
![image](https://user-images.githubusercontent.com/64090632/230789668-ee94ac87-6c09-472b-a5b2-e6f2d85366eb.png)
![image](https://user-images.githubusercontent.com/64090632/230789706-413c08a4-9fe5-41c7-be2e-d08c09e29ede.png)
![image](https://user-images.githubusercontent.com/64090632/230789719-84e13169-8e5b-4942-a1cc-cd71542e7be9.png)
![image](https://user-images.githubusercontent.com/64090632/230789745-d146e4c9-11d7-4eac-9093-55ca77df27d8.png)
  
</details>

### Установка

Предварительно обновим пакеты
```
sudo apt update && sudo apt upgrade -y
```

Установим пакеты перед тем, как будем ставить Xrdp
```
sudo apt install -y xfce4 xfce4-goodies xorg dbus-x11 x11-xserver-utils
```

Установка Xrdp
```
sudo apt install xrdp 
```

Служба автоматически запустится после завершения процесса установки, но мы можем проверить, запущена ли служба Xrdp
```
sudo systemctl status xrdp
```


На компьютере с Windows с которого будем подключаться к ReSpeaker набираем в командной строке
```
mstsc
```

Вводим IP адрес ReSpeaker и заходим под учетной записью пользователя, под которым мы и заходим через консоль