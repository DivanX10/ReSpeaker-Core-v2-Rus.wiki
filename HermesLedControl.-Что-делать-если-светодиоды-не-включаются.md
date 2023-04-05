Мне неизвестно по какой причине светодиоды не включаются корректно и работает это как-то странно. Когда запускаешь python скрипт на запуск светодиодов, то на несколько секунд можно включить через HermesLedControl цвето эффекты. Я решил использовать костыль в виде запуска отдельного python скрипта на включение светодиодов и это работает. Без запуска python скрипта встроенные светоэффекты не срабатывают.

Остановим службу HermesLedControl
```
sudo systemctl stop hermesledcontrol
```

Откроем HermesLedControl.py
```
nano /home/respeaker/HermesLedControl/models/HermesLedControl.py
```

Добавим в начало страницы `import subprocess`

![image](https://user-images.githubusercontent.com/64090632/229907888-ed9c3998-4983-4fd0-978c-67f5ba09e8a7.png)

Находим строчку `self._logger.debug("On listen received but it wasn't for me")` и следующей строкой добавляем код, где мы указываем путь к python скрипту который будем запускать 

```
subprocess.call("sudo python2 /home/respeaker/leds/led_wakeup.py", shell=True)
```

![image](https://user-images.githubusercontent.com/64090632/229959166-e08718ce-f8dc-490e-9da8-4618730267c2.png)


Сохраняем изменение и запускаем службу HermesLedControl
```
sudo systemctl start hermesledcontrol
```

