### Введение
[HermesLedControl](https://github.com/project-alice-assistant/HermesLedControl) позволяет управлять светодиодами на ReSpeaker Core v2 и работает как дополнение к Rhasspy. Обращаясь к колонке, светодиоды будут мигать. Можно использовать готовые наборы анимации: 'google', 'alexa', 'projectalice', 'kiboost' или создать свои.


> Важно! [Скрипты Pixel Ring](https://github.com/respeaker/pixel_ring/tree/master/examples) работают на ReSpeaker Core v2, но в них пропсиан код на включение и выключение светодиодов и когда скрипт отрабатывает, то HermesLedControl не может включить светодиоды и не будут светодиоды ари активации различных функции. 

Если вы все таки запускали скрипты Pixel Ring, то скачайте мой набор скриптов и запустите файлик `turn_on_leds.py`

Скачать архивный файл leds_ring.zip
```
wget https://github.com/DivanX10/ReSpeaker-Core-v2-Rus/raw/main/files/leds_ring.zip
```

Распаковать архивный файл leds_ring.zip
```
unzip leds_ring.zip
```

Запустить `turn_on_leds.py` можно командой. Указываем путь к файлу
```
sudo /home/respeaker/leds_ring/python2 turn_on_leds.py
```

> Обязательно читаем [Как включить светодиоды](https://github.com/DivanX10/ReSpeaker-Core-v2-Rus/wiki/Как-включить-светодиоды), без этого у нас не будут работать светодиоды, так как для их работы требуются повышенные права и пользователь должен быть в группе `spi`

### Установка HermesLedControl

Скачаем установщик, который сам все делает. Наша задача правильно отвечать на вопросы
```
wget https://gist.githubusercontent.com/Psychokiller1888/a9826f92c5a3c5d03f34d182fda1ce4c/raw/d130b0c538424b9c70a3cacdfbd1bddd7605ab9c/hlc_download.sh
```

Дадим скрипту разрешение на запуск 
```
sudo chmod +x hlc_download.sh
```

Запустим скрипт
```
sudo ./hlc_download.sh
```

Во время установки выберем rhasspy, указав цифру 2
 
![image](https://user-images.githubusercontent.com/64090632/229897850-7cc4514e-cadf-405f-b5fc-dc975d262925.png)


Укажем путь к профилю rhasspy `/home/respeaker/.config/rhasspy/profiles/ru/profile.json`

![image](https://user-images.githubusercontent.com/64090632/229898143-51347bc6-d969-4170-baa7-ab78f25bae2a.png)

Выберем respeakerCoreV2, указав цифру 9

![image](https://user-images.githubusercontent.com/64090632/229898259-88125129-e6bf-4cbd-b0c2-b7cd5b53a89d.png)

Выбираем любую анимацию для работы светодиодов. Я выбрал google, указав цифру 2

![image](https://user-images.githubusercontent.com/64090632/229898569-497a6437-96ed-4533-b361-c7745391cb7f.png)

Оставляем как есть

![image](https://user-images.githubusercontent.com/64090632/229898669-95dcf40a-0d1e-4661-8b1d-e0c6a722b378.png)

Отказываемся от установки DoA, указав `no` или цифру '2'

![image](https://user-images.githubusercontent.com/64090632/229898790-5b4946c6-c487-4491-b316-83ac5d708de7.png)

Далее пойдет процесс установки. Ждем окончания установки и в конце не соглашаемся на применение настроек для respeakerCoreV2. Нам это не нужно, так как сотрет настройки звука

![image](https://user-images.githubusercontent.com/64090632/229899155-99f4cf3a-79ba-483a-b794-6a465c1fd06e.png)

Соглашаемся на применение настроек для ReSpeaker Core v2

![image](https://user-images.githubusercontent.com/64090632/230176981-5c8bcfed-cd8e-4085-8435-3c56da26e600.png)


Установка завершена

![image](https://user-images.githubusercontent.com/64090632/230177143-4d54108e-47c0-453b-9734-e3c7ee388af7.png)


Проверим статус службы HermesLedControl, чтобы убедиться в том, что служба HermesLedControl запущена 
```
sudo systemctl status hermesledcontrol
```

> Важно! При первом запуске HermesLedControl светодиоды на ReSpeaker Core v2 у нас работать не будут. Чтобы светодиоды заработали, их нужно включить через скрипт `turn_on_leds.py`. Читаем "[Как включить светодиоды](https://github.com/DivanX10/ReSpeaker-Core-v2-Rus/wiki/Как-включить-светодиоды)"

Если файл `turn_on_leds.py` находится в /home/respeaker/leds_ring/, то запускаем так
```
sudo /home/respeaker/leds_ring/python turn_on_leds.py
```

С первого раза может не запуститься, так что можно даже запустить один скрипт, а после второй, например

```
sudo /home/respeaker/leds_ring/python led_wakeup.py
sudo /home/respeaker/leds_ring/python turn_on_leds.py
```

После этого в Rhasspy нажимаем на кнопку Wake Up и нас должны заработать светодиоды через HermesLedControl

![image](https://user-images.githubusercontent.com/64090632/230187933-d82c0ea2-653c-4b2e-939b-45a70c2b1620.png)


Запуск скрипта turn_on_leds.py включает светодиоды и они будут работать до перезагрузки ОС, но стоит перезагрузить ОС, HermesLedControl не сможет управлять светодиодами, поэтому мы создадим автозагрузку python скрипта `turn_on_leds.py`

Создаем службу `ledsring.service`

```
sudo nano /etc/systemd/system/ledsring.service
```

Добавляем в созданный файлик `ledsring.service`

```
[Unit]
Description=Leds Ring
After=multi-user.target

[Service]
Type=simple
ExecStart=/usr/bin/python2 /home/respeaker/leds_ring/turn_on_leds.py

[Install]
WantedBy=multi-user.target

```

Перезапускаем демон
```
sudo systemctl daemon-reload
```

Активируем автозагрузку службы ledsring.service
```
sudo systemctl enable ledsring.service
```

Запустим службу ledsring.service
```
sudo systemctl start ledsring.service
```

Для теста перезагружаем систему и если все сделано верно, то при обращении к Rhasspy светодиоды начнут мигать
```
reboot
```


***
### Конфигурационный файл HermesLedControl

Конфигурационный файл HermesLedControl править аккуратно, не добавлять ничего лишнего, только можно изменить текущие строки,  например указать паттерны для работы цветового эффекта, а их 4 вида:

* pattern: "google"
* pattern: "alexa"
* pattern: "projectalice"
* pattern: "kiboost"

Так выглядит правильная настройка в `configuration.yml`
```
engine: "rhasspy"
pathToConfig: "/home/respeaker/.config/rhasspy/profiles/ru/profile.json"
hardware: "respeakerCoreV2"
pattern: "google"
enableDoA: false
```

Открыть `configuration.yml` можно командой

```
sudo nano /home/respeaker/.config/HermesLedControl/configuration.yml
```

После правки паттерна или что-то еще в `configuration.yml`, обязательно перезапускаем службу HermesLedControl
```
sudo systemctl restart hermesledcontrol
```


***
### Отладочный режим

Если нужно что-то проверить, посмотреть вывод логов в консоль, попробовать различные паттерны или другие параметры, то можно перевести HermesLedControl в режим отладки.

Останавливаем службу HermesLedControl
```
sudo systemctl stop hermesledcontrol
```

Переходим в папку HermesLedControl
```
cd /home/respeaker/HermesLedControl
```

и запустим с аргументами. На примере я запустил HermesLedControl со своими аргументами. Подробнее с аргументами можно ознакомиться [здесь](https://github.com/project-alice-assistant/HermesLedControl/wiki/Arguments-customization)

```
./venv/bin/python main.py --debug=True --engine=rhasspy --hardware=respeakerCoreV2 --mqttServer=localhost --mqttPort=1883 --clientId=respeakerv2 --leds=12 --pattern=google --pathToConfig=/home/respeaker/.config/rhasspy/profiles/ru/profile.json
```

***

### Справочная информация

Запустить службу HermesLedControl
```
sudo systemctl start hermesledcontrol
```

Остановить службу HermesLedControl
```
sudo systemctl stop hermesledcontrol
```

Перезапустить службу HermesLedControl
```
sudo systemctl restart hermesledcontrol
```

Проверить статус службу HermesLedControl
```
sudo systemctl status hermesledcontrol
```

Активировать автозапуск службы HermesLedControl
```
sudo systemctl enable hermesledcontrol.service
```
Остановить автозапуск службы HermesLedControl
```
sudo systemctl disable hermesledcontrol.service
```

Открыть и отредактировать файл hermesledcontrol.service
```
sudo nano /etc/systemd/system/hermesledcontrol.service
```

Попасть в виртуальное окружение HermesLedControl
```
cd /home/respeaker/HermesLedControl
source ./venv/bin/activate
```



### Источники
* [HermesLedControl](https://github.com/project-alice-assistant/HermesLedControl)
* [HermesLedControl Arguments customization](https://github.com/project-alice-assistant/HermesLedControl/wiki/Arguments-customization)
