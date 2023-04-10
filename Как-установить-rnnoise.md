
### Установка

Установить компилятор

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

Скомпилировать сборку
```
git clone https://github.com/noisetorch/NoiseTorch
cd NoiseTorch
make
```


Установка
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


### Источники
* [Real-time Noise Suppression Plugin](https://github.com/werman/noise-suppression-for-voice)
* [NoiseTorch-ng](https://github.com/noisetorch/NoiseTorch#download--install)
