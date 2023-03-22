Доступ по SFTP уже включен в образ для ReSpeaker Core v2, поэтому нет необходимости ставить SFTP, но несмотря на то, что учетная запись root есть и пароль тоже есть, войти с учетной записью root по SFTP не получится. Необходимо отредактировать файл `sshd_config`

Если не создавали свой пароль для пользователя root, то нужно установить пароль
```
sudo passwd root
```

Открываем файл sshd_config
```
sudo nano /etc/ssh/sshd_config
```

Добавляем в любое место 
```
PermitRootLogin yes
```

![image](https://user-images.githubusercontent.com/64090632/226935849-cc25b07c-6231-481d-bc55-80ab10cfbcdb.png)


Перезапускаем службу service ssh, чтобы изменения вступили в силу

```
sudo service ssh restart
```

Пробуем подключиться к ReSpeaker Core v2. Я использую TotalCMD и плагин SFTP. Мои настройки плагина SFTP в TotalCMD для доступа к ReSpeaker Core v2
* О плагине SFTP для TotalCMD читаем [здесь](https://www.ghisler.com/plugins.htm)
* [Скачать плагин SFTP для TotalCMD](https://www.totalcommander.ch/win/fs/sftpplug_src.zip)

![image](https://user-images.githubusercontent.com/64090632/226936742-ad73e5cf-d675-4aee-8bab-c5974ca54eff.png)
![image](https://user-images.githubusercontent.com/64090632/226938160-ea3362ef-d836-469c-9a34-3417bc198cbd.png)

