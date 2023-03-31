Для некоторых систем может потребоваться Python 3.9, например [Vosk](https://alphacephei.com/vosk/install) или [Home Assistant](https://mantikor.github.io/docs/installation/virtualenv/).


Обновим пакеты 
```
sudo apt update && sudo apt upgrade -y
```

Установим необходимые зависимости, чтобы иметь возможность собирать Python 3.9 из исходного кода.
```
sudo apt install build-essential zlib1g-dev libncurses5-dev libgdbm-dev libnss3-dev libssl-dev libsqlite3-dev libreadline-dev libffi-dev curl libbz2-dev
```

Загрузим Python 3.9
```
wget https://www.python.org/ftp/python/3.9.9/Python-3.9.9.tgz
```

Загрузим архив и распакуем
```
tar xzf Python-3.9.9.tgz
```

Переходим в извлеченный каталог и запускаем команду configure, чтобы проверить, доступны ли необходимые зависимости. В команде флаг –enable-optimizations используется для оптимизации двоичного файла и запуска нескольких тестов.
```
cd Python-3.9.9
./configure --enable-optimizations
```

Когда проверка будет завершена, соберем Python 3.9 из исходного кода. Не забудьте ускорить процесс, используя флаг -j. Это определяет количество ядер в нашей системе.  

Команда показывает ядра вашей системы.
```
nproc
```

В ReSpeaker 4 ядра, поэтому запускаем сборку с 4-мя ядрами
```
make -j 4
```

Когда make будет завершена, продолжим установку Python 3.9
```
sudo make altinstall
```

После установки Python 3.9 нужно проверить версию Python
```
python3.9 --version
```