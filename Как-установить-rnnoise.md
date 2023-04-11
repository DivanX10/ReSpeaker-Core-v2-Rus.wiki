
### Установка

Установить компилятор GO

Скачаем архив
```
wget https://go.dev/dl/go1.20.3.linux-armv6l.tar.gz
```

Распакуем архив в `/usr/local`
```
sudo tar -C /usr/local -xzf go1.20.3.linux-armv6l.tar.gz
```


```
echo "export PATH=/usr/local/go/bin:${PATH}" | sudo tee -a $HOME/.profile
```


```
source $HOME/.profile
```

Проверим версию
```
go version
```

Должно отобразить версию go

![image](https://user-images.githubusercontent.com/64090632/231124362-57a87de7-25b8-442b-afc9-46f48f09c11d.png)


Скомпилировать сборку
```
git clone https://github.com/noisetorch/NoiseTorch
cd NoiseTorch
make
```

Так выглядит успешная компиляция NoiseTorch-ng

![image](https://user-images.githubusercontent.com/64090632/231125891-c7829874-51ce-4c6a-9bb2-6e2040c729a7.png)



После того как успешно скопилировали NoiseTorch-ng, приступаем к установке
```
mkdir -p ~/.local/bin
cp ./bin/noisetorch ~/.local/bin/
cp ./assets/noisetorch.desktop ~/.local/share/applications
cp ./assets/icon/noisetorch.png ~/.local/share/icons/hicolor/256x256/apps
```

С gnome это можно сделать с помощью
```
gtk-update-icon-cache
```

Предоставьте ему необходимые разрешения с помощью setcap
```
sudo setcap 'CAP_SYS_RESOURCE=+ep' ~/.local/bin/noisetorch
```

Запускать `noisetorch` в терминале на удаленном рабочем столе
```
~/.local/bin/noisetorch
```
![image](https://user-images.githubusercontent.com/64090632/231127560-1e989986-14db-4202-b1a7-d9f73d73eea9.png)


### Источники
* [Real-time Noise Suppression Plugin](https://github.com/werman/noise-suppression-for-voice)
* [NoiseTorch-ng](https://github.com/noisetorch/NoiseTorch#download--install)
