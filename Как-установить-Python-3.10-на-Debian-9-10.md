Для некоторых систем может потребоваться Python 3.10, а у нас к примеру стоит Debian 9 и нет желания обновляться до Debian 10 или 11. Учитывая тот факт, что звуковая карта не работает на Debian 11, я так и не понял по какой причине так происходит.


Обновим пакеты 
```
sudo apt update && sudo apt upgrade
```

Установим необходимые зависимости, чтобы иметь возможность собирать Python 3.10 из исходного кода.
```
sudo apt install build-essential zlib1g-dev libncurses5-dev libgdbm-dev libnss3-dev libssl-dev libreadline-dev libffi-dev libsqlite3-dev wget libbz2-dev
```
