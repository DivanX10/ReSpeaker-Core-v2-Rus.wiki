### Введение
HermesLedControl позволяет управлять светодиодами на ReSpeaker и работает как дополнение к Rhasspy. Обращаясь к колонке, светодиоды будут мигать так, как нам хочется. Можно использовать готовые наборы анимации или создать свои.

> Важно! Светодиоды на ReSpeaker Core v2 через HermesLedControl работают, но имеют некоторую странность. Светодиоды могут включаться, а могут и не включаться, а запуская свой скрипт для включения светодиодов, анимация светодиодов отрабатывает и в чем такая причина пока не ясно. Подробнее читайте [HermesLedControl. Что делать если светодиоды не включаются](https://github.com/DivanX10/ReSpeaker-Core-v2-Rus/wiki/HermesLedControl.-Что-делать-если-светодиоды-не-включаются)

> Обязательно читаем [Как включить светодиоды](https://github.com/DivanX10/ReSpeaker-Core-v2-Rus/wiki/Как-включить-светодиоды), без этого у нас не будут работать светодиоды, так как для их работы требуются повышенные права и пользователь должен быть в группе `spi`

### Установка
> Рекомендуется HermesLedControl устанавливать под пользователем root, чтобы у HermesLedControl был доступ к `spidev0.0` и `spidev0.1` для включения светодиодов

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

Отказываемся от установки DoA, указав `no`

![image](https://user-images.githubusercontent.com/64090632/229898790-5b4946c6-c487-4491-b316-83ac5d708de7.png)

Далее пойдет процесс установки. Ждем окончания установки и в конце не соглашаемся на применение настроек для respeakerCoreV2. Нам это не нужно, так как сотрет настройки звука

![image](https://user-images.githubusercontent.com/64090632/229899155-99f4cf3a-79ba-483a-b794-6a465c1fd06e.png)


Отказываемся на применение настроек для respeakerCoreV2

![image](https://user-images.githubusercontent.com/64090632/229899531-08869eab-e09a-42a1-8e4c-bdf7cbe56b27.png)


Установка завершена

![image](https://user-images.githubusercontent.com/64090632/229899665-0cd9565d-df48-4b53-a5ff-8a4dd1a3ccc9.png)


### Проверка работы
Прежде чем задать настройки, можно провести отладку. Запустить предварительно со своими параметрами и посмотреть в консоли вывод сообщении и можно увидеть, работают ли светодиоды

После успешной установки HermesLedControl остановим службу HermesLedControl

```
sudo systemctl stop hermesledcontrol
```

Проверить статус службы
```
sudo systemctl status hermesledcontrol
```

Переходим в папку HermesLedControl, указываем путь к папке
```
cd /root/HermesLedControl
```



### Источники
* [HermesLedControl](https://github.com/project-alice-assistant/HermesLedControl)
* [HermesLedControl Arguments customization](https://github.com/project-alice-assistant/HermesLedControl/wiki/Arguments-customization)
