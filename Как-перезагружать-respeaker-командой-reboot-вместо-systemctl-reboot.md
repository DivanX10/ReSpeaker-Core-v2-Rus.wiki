Данный вариант может произойти, если мы собрали свой образ и не включили алиасы. Исправляется это просто


Заходим под пользователем root, открываем папку пользователя root и редактируем файл ~.bashrc
```
nano ~/.bashrc
```
В конец строки добавляем

```
alias poweroff='systemctl poweroff'
alias reboot='systemctl reboot'
```


![image](https://user-images.githubusercontent.com/64090632/229310200-80ef127e-3b3d-4e08-984d-e364ce7b028e.png)

Перезагружаем командой
```
reboot
```
