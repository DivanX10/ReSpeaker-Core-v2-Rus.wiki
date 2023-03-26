Для некоторых систем может потребоваться Python 3.10, например [Vosk](https://alphacephei.com/vosk/install) или [Home Assistant](https://mantikor.github.io/docs/installation/virtualenv/), а у нас к примеру стоит Debian 9 и нет желания обновляться до Debian 10 или 11. Учитывая тот факт, что звуковая карта не работает на Debian 11, я так и не понял по какой причине так происходит.


Обновим пакеты 
```
sudo apt update && sudo apt upgrade
```

Установим необходимые зависимости, чтобы иметь возможность собирать Python 3.10 из исходного кода.
```
sudo apt install build-essential zlib1g-dev libncurses5-dev libgdbm-dev libnss3-dev libssl-dev libreadline-dev libffi-dev libsqlite3-dev wget libbz2-dev
```

Загрузим Python 3.10
```
wget https://www.python.org/ftp/python/3.10.0/Python-3.10.0rc2.tgz
```

Загрузим архив и распакуем
```
tar -xf Python-3.10.*.tgz
```

Переходим в извлеченный каталог и запускаем команду configure, чтобы проверить, доступны ли необходимые зависимости. В команде флаг –enable-optimizations используется для оптимизации двоичного файла и запуска нескольких тестов.
```
cd Python-3.10.0rc2
./configure --enable-optimizations
```

Когда проверка будет завершена, соберем Python 3.10 из исходного кода. Не забудьте ускорить процесс, используя флаг -j. Это определяет количество ядер в нашей системе.  

Команда показывает ядра вашей системы.

```
nproc
```

Запускаем сборку с 4-мя ядрами
```
make -j 4
```

Когда make будет завершена, продолжим установку Python 3.10 на Debian
```
sudo make altinstall
```

После установки Python 3.10 нужно проверить версию Python
```
python3.10 --version
```