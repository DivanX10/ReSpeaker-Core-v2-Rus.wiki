### Пояснение

Для успешного запуска Home Assistant рекомендуется ставить на Debian 11. Последняя рекомендуемая версия Home Assistant 2023.1.7, которая может работать с python 3.9, а начиная с Home Assistant 2023.1.7 будет требовать python 3.10.

Можно установить Home Assistant в Docker и использовать Home Assistant любой версии без каких либо проблем. Home Assistant на Debian 11 нужен для того, чтобы отлавливать в MQTT от Rhasspy события и запускать светодиоды на ReSpeaker. Если это реализовать через Docker средствами ssh, то будет задержка
в 5 секунд. Это связано с тем, что скрипт в Home Assistant проходит авторизацию (настроен беспарольный доступ), далее запускает python скрипт на Debian 10, а проект [HermesLedControl ](https://github.com/project-alice-assistant/HermesLedControl) не работает для ReSpeaker. Читаем [Issues](https://github.com/project-alice-assistant/HermesLedControl/issues/125), поэтому возникает вопрос как рулить светодиодами. Решение, ставим Home Assistant на Debian 11, убираем прослойку Docker и ssh.

Установить Home Assistant на Debian 10 по официальной документации оказалось не так просто, так как есть свои нюансы и я поделюсь как можно на ReSpeaker установить Home Assistant. На ReSpeaker нельзя установить Home Assistant последней версии из-за того, что на Debian 10 пакет rustc имеет версию 1.41 и не соответствует требованиям Home Assistant, а для установки Home Assistant требуется `rustc 1.48`, отсюда и возникает проблема с установкой Home Assistant последней версии. Поэтому Home Assistant будем ставить на Debian 11


Когда ставил Home Assistant последней версии на Debian 10, то получал вот такую ошибку

```
Python: 3.9.1
платформа: Linux-4.4.138-respeaker-r0-armv7l-with-glibc2.28
количество пунктов: n/a
setuptools: 67.6.1
setuptools_rust: 1.5.2
rustc: 1.41.1
============================= ПОМОЩЬ В ОТЛАДКЕ=============================

ошибка: Rust 1.41.1 не соответствует требованиям расширения >=1.48.0
[конец вывода]

          =============================DEBUG ASSISTANCE=============================
          If you are seeing a compilation error please try the following steps to
          successfully install cryptography:
          1) Upgrade to the latest pip and try again. This will fix errors for most
             users. See: https://pip.pypa.io/en/stable/installing/#upgrading-pip
          2) Read https://cryptography.io/en/latest/installation/ for specific
             instructions for your platform.
          3) Check our frequently asked questions for more information:
             https://cryptography.io/en/latest/faq/
          4) Ensure you have a recent Rust toolchain installed:
             https://cryptography.io/en/latest/installation/#rust

          Python: 3.9.1
          platform: Linux-4.4.138-respeaker-r0-armv7l-with-glibc2.28
          pip: n/a
          setuptools: 67.6.1
          setuptools_rust: 1.5.2
          rustc: 1.41.1
          =============================DEBUG ASSISTANCE=============================
```

### Установка Home Assistant на Debian 11

Устанавливаем Home Assistant в виртуальную среду python

Обновим систему
```
sudo apt update && apt upgrade -y
```

Перед установкой Home Assistant необходимо установить python 3.9. Читаем Установка python 3.9. Поставим необходимые библиотеки
```
sudo apt-get install -y python3 python3-dev python3-venv python3-pip bluez libffi-dev libssl-dev libjpeg-dev zlib1g-dev autoconf build-essential libopenjp2-7 libtiff5 libturbojpeg0-dev tzdata
```

Cоздаем локального пользователя homeassistant для работы Home Assistant Core.
```
sudo useradd -rm homeassistant -G dialout,gpio,i2c
```

Создаем папку `homeassistant` в папке srv
```
sudo mkdir /srv/homeassistant
```
Установим пароль пользователю homeassistant
```
passwd homeassistant
```

Назначаем папке пользователя `homeassistant`
```
sudo chown homeassistant:homeassistant /srv/homeassistant
```

Создаем виртуальное окружение для Home Assistant Core, для этого переключимся на пользователя homeassistant, а после устанавливаем Home Assistant
> Обратите внимание, что я использую `python3.9 -m venv .`. это связано с тем, что в Debian 10 по умолчанию установлен python 3.7 и если мы запустим python3 -m venv ., то мы запустим виртуальное окружение с той версией python, которая установлена в Debian 10, а это python 3.7 и мы не сможем запустить Home Assistant, так как будем получать предупреждение о том, что необходимо использовать python не ниже python 3.8. Ставить python 3.10 не стоит, так как у нас последняя версия Home Assistant не запустится из-за отсутствующего пакета `rustc: 1.48` в Debian 10

```
sudo -u homeassistant -H -s
cd /srv/homeassistant
python3 -m venv .
source bin/activate
python3 -m pip install wheel
```

Установим Home Assistant версии 2023.1.7
```
pip3 install homeassistant==2023.1.7
```

Если во время запуска возникли проблемы с установкой, то вероятно не установились пакеты, нужно смотреть требования пакетов в архиве Home Assistant. Скачаем [архив Home Assistant](https://github.com/home-assistant/core/tags) с нужной версией, открываем архив, находим файл `requirements.txt ` где указаны необходимые пакеты для работы

После успешной установки Home Assistant запустим в ручном режиме
```
hass
```
