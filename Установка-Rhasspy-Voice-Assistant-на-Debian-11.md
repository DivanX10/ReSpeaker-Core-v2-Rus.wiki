> Rhasspy Voice Assistant на Debian 11 ставится также как и на Debian 10, но есть тут некоторые проблемы, а именно проблема с пакетами. Установка Rhasspy Voice Assistant на Debian 11 не пройдет гладко, как на Debian 10, но если все же хочется установить Rhasspy Voice Assistant на Debian 11, то эта инструкция поможет установить Rhasspy Voice Assistant на Debian 11

### Установка Rhasspy Voice Assistant на Debian 11

Нам нужно скачать пакет `rhasspy_armhf.deb` и пересобрать его. нам нужно в записи для установки изменить пакет `libgfortran4` на `libgfortran5`
```
mkdir /home/rhasspy
cd /home/rhasspy
wget wget https://github.com/rhasspy/rhasspy/releases/download/v2.5.11/rhasspy_armhf.deb
dpkg-deb --extract rhasspy_armhf.deb tmp
dpkg-deb --control rhasspy_armhf.deb tmp/DEBIAN
```

Открываем /home/rhasspy/tmp/DEBIAN/control, находим libgfortran4 и правим на libgfortran5
```
sed -i 's/\libgfortran4\b/libgfortran5/g' /home/rhasspy/tmp/DEBIAN/control
```

Собираем пакет
```
sudo dpkg --build tmp rhasspy_armhf.deb
```

Перед установкой Rhasspy установим пакеты, без которых Rhasspy не запустится и будет ругаться

Установим пакеты 
```
sudo apt install -y python3-espeak jq sox libsox-fmt-mp3 python3-pyaudio libatlas3-base libopenblas-base portaudio19-dev mosquitto supervisor
```

Если возникают ошибки при установки пакетов
```
sudo apt --fix-broken install
```

Устанавливаем Rhasspy
```
sudo dpkg -i rhasspy_armhf.deb
```

Настроим mosquitto
```
sudo nano /etc/mosquitto/conf.d/mosquitto.conf
```

Добавляем
```
listener 1883
listener 12183
allow_anonymous true
```

Запускаем mosquitto
```
sudo systemctl is-enabled mosquitto
```

Проверяем статус
```
sudo systemctl status mosquitto
```
Команды mosquitto

Посмотреть статус mosquitto
```
sudo systemctl status mosquitto
```

Запустить mosquitto
```
sudo systemctl start mosquitto
```
Остановить mosquitto
```
sudo systemctl stop mosquitto
```

Перезапустить mosquitto
```
sudo systemctl restart mosquitto
```
---------------------------------------------------------------------------------------------

Пробный запуск
```
PATH="$PATH:/usr/sbin" rhasspy --profile ru
```
---------------------------------------------------------------------------------------------
Если запуск прошел успешно, то необходимо добавить в автозапуск. Создадим службу для запуска rhasspy

Создадим файл-службу rhasspy.service
```
sudo nano /etc/systemd/system/rhasspy.service
```

Добавим запись
```
[Unit]
Description=Rhasspy Service
After=network-online.target

[Service]
Type=simple
User=respeaker
Group=respeaker
WorkingDirectory=/home/respeaker/.config/rhasspy/
ExecStart=/bin/bash -lc '/usr/bin/rhasspy --profile ru 2>&1 | cat'

StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=rhasspy
Restart=on-failure
RestartSec=30

[Install]
WantedBy=multi-user.target
```

Если хотите использовать шумоподавление в Rhasspy, то надо добавить код в автозагрузку. Подробнее про шумоподавление читаем [здесь](https://habr.com/ru/articles/243977/)
```
ExecStart=/bin/bash -lc 'PULSE_PROP="filter.want=echo-cancel" /usr/bin/rhasspy --profile ru 2>&1 | cat'
```

Полностью выглядит так
```
[Unit]
Description=Rhasspy Service
After=network-online.target

[Service]
Type=simple
User=respeaker
Group=respeaker
WorkingDirectory=/home/respeaker/.config/rhasspy/
ExecStart=/bin/bash -lc 'PULSE_PROP="filter.want=echo-cancel" /usr/bin/rhasspy --profile ru 2>&1 | cat'

StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=rhasspy
Restart=on-failure
RestartSec=30

[Install]
WantedBy=multi-user.target
```


Назначаем владельца папке, укажем пользователя и группу respeaker
```
chown respeaker:respeaker /home/respeaker/.config/rhasspy
```

Активируем службу rhasspy.service
```
sudo systemctl --system enable rhasspy.service
```

Запустим службу rhasspy.service
```
sudo systemctl --system start rhasspy.service
```

Проверим статус службы rhasspy.service
```
sudo systemctl --system status rhasspy.service
```



### Команды для управления службой rhasspy.service

Заблокировать службу rhasspy.service
```
sudo systemctl --system disable rhasspy.service
```

Активировать службу rhasspy.service
```
sudo systemctl --system enable rhasspy.service
```

Запустить службу rhasspy.service
```
sudo systemctl --system start rhasspy.service
```

Остановить службу rhasspy.service
```
sudo systemctl --system stop rhasspy.service
```

Перезапустить службу rhasspy.service
```
sudo systemctl --system restart rhasspy.service
```

Посмотреть статус службы rhasspy.service
```
sudo systemctl --system status rhasspy.service
```

Перезапуск демона
```
sudo systemctl daemon-reload
```

---------
### Возможные ошибки после установки

При установке пакетов из файлов с помощью команды apt пакеты и их зависимости устанавливаются автоматически, но при успешном завершении установки выдается предупреждение:
```
N: Download is performed unsandboxed as root as file ... couldn't be accessed by user '_apt'. - pkgAcquire::Run (13: Отказано в доступе)

или

N: Загрузка выполняется от лица суперпользователя без ограничений песочницы, так как файл «...» недоступен для пользователя «_apt». - pkgAcquire::Run (13: Отказано в доступе)
```

Это предупреждение о том, что программа установщик, не имея нужных прав доступа к текущему каталогу, вынуждена была получить привилегии root для выполнения установки.  Установка при этом завершается успешно, и предупреждение можно игнорировать, однако с точки зрения безопасности, правильнее по возможности исключить работу с привилегиями root. Для того, чтобы исключить это предупреждение, нужно на время выполнения установки предоставить служебному пользователю _apt права на доступ к текущему каталогу и к его родительским каталогам.
Для установки может быть удобно использовать системный каталог временных файловых объектов /tmp/. Примерный сценарий для установки из временного каталога:

```
sudo apt install-y acl
pushd `mktemp -d`
setfacl -m u:_apt:rwx `pwd`
sudo apt install ~/rhasspy_armhf.deb
popd
```

Если доступ к папкам запрещен, значит папкам присвоен другой пользователь, необходимо папкам присвоить пользователя respeaker и также добавить в группу respeaker

Назначаем владельца папке, укажем пользователя и группу respeaker
```
chown respeaker:respeaker /home/respeaker/.config/rhasspy
```


Если в Rhasspy микрофон работает некорректно, например может записать речь, но не распознает что мы говорим, то ставим пакет `PyAudio`
```
pip install PyAudio
```

Если в Rhasspy звук не выводится, а звуковая карта точно работает, то ставим пакет `portaudio19-dev`
```
sudo apt install -y portaudio19-dev
```

Можно установить все пакеты для работы микрофона и аудио
```
sudo apt update && sudo apt install espeak ffmpeg libespeak1 portaudio19-dev
```

и установить эти пакеты
```
pip install wheel pyttsx3 PyAudio webrtcvad
```


Если служба rhasspy.service не запустилась, то выходим из учётной записи с правами root и запускаем от имени простого пользователя

Экспортировать
```
export PATH=$PATH:/usr/local/sbin
```

Для справки
> /sbin/usr/sbin и /usr/local/sbin по умолчанию не находятся в $PATHs обычных пользователей, потому что эти каталоги, как правило, содержат "опасные" исполняемые файлы. Такие вещи, как fdisk или deluser которые требуют прав администратора и могут нанести вред вашему компьютеру. По умолчанию они должны быть в root path, и вам root все равно нужно их запускать, поэтому было бы неплохо не добавлять их в $PATH обычного пользователя.

