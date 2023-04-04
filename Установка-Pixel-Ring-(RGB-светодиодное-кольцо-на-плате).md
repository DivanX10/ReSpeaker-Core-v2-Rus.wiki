Документация [Pixel Ring](https://github.com/respeaker/pixel_ring)

Pixel Ring это RGB светодиодное кольцо на плате

![image](https://user-images.githubusercontent.com/64090632/226912324-1a4efc51-898b-478e-b366-2403a4b56e00.png)
![image](https://user-images.githubusercontent.com/64090632/226912406-c07c1065-e6f6-4a41-9a37-4725e49a4141.png)


> Важно! Перед тем как ставить [Pixel Ring](https://github.com/respeaker/pixel_ring), нужно убедиться, что у нас доступны GPIO (см. скриншот ниже). Если GPIO у нас не отображаются, то Pixel Ring работать не будет. Запомните: Нет GPIO - не работает Pixel Ring

> Обязательно должны быть установлены пакеты MRAA и UPM, а после, проверить наличие GPIO. Пакеты MRAA и UPM спокойно и без проблем устанавливаются на Debian 9 после обновления пакетов командой `apt-get update && apt-get upgrade -y`. Если не обновить пакеты, то мы не сможем установить пакеты MRAA и UPM

> Если вы установили сразу Debian 10 и не установили пакеты MRAA и UPM, то необходимо добавить в список репозитории 

Открываем sources.list
```
sudo nano /etc/apt/sources.list
```

Добавляем в sources.list
```
deb [arch=armhf] http://respeaker.seeed.io/deb stretch main
```

Обновляем пакеты
```
sudo apt-get update && apt-get upgrade -y
```

Устанавливаем пакеты
```
sudo apt install -y python-mraa python-upm libmraa1 libupm1 mraa-tools
```

Проверить наличие GPIO командой 
```
mraa-gpio list
```

![image](https://user-images.githubusercontent.com/64090632/226943092-58dee136-2ef8-4718-8102-7583351f04f9.png)


Здесь почти все тоже самое как в официальной инструкции, но для работы Pixel Ring нужно установить `pip install setuptools-scm`

```
git clone --depth 1 https://github.com/respeaker/pixel_ring.git
cd pixel_ring
pip install setuptools-scm
pip install -U -e .
```

> Важно! Скрпиты запускать от пользователя root или через sudo и обязательно пользователь должен быть в группе `spi`

Проверяем работу ReSpeaker Core v2.0
```
sudo python examples/respeaker_v2_pixel_ring.py
```
или
```
sudo python ~/pixel_ring/examples/respeaker_v2_pixel_ring.py
```

Возможно понадобиться установить
```
sudo python3 -m pip install -U pip
sudo python3 -m pip install -U setuptools
```

### Источники
[MRAA and UPM](https://github.com/respeaker/get_started_with_respeaker/blob/master/docs/ReSpeaker_Core_V2/mraa_upm.md)