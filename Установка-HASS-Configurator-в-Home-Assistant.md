### Описание

HASS-конфигуратор - это небольшое веб-приложение (вы получаете к нему доступ через веб-браузер), которое предоставляет файловую систему-браузер и текстовый редактор для изменения файлов на компьютере, на котором запущен конфигуратор. Он был создан для того, чтобы упростить настройку домашнего помощника. Он оснащен редактором Ace, который поддерживает подсветку синтаксиса для различных языков кода/разметки. Файлы YAML (язык по умолчанию для файлов конфигурации Home Assistant) будут автоматически проверены на наличие синтаксических ошибок при редактировании.

### Установка

В Docker Portainer откройте Stack и добавьте следующее

![image](https://user-images.githubusercontent.com/64090632/227571132-ae201305-6adf-43e4-9e07-0585294515b8.png)

```
version: "3.8"
services:
  configurator:
    container_name: hass-configurator
    restart: unless-stopped
    image: causticlab/hass-configurator-docker:latest
    privileged: true
    network_mode: bridge
    ports:
      - 3218:3218/tcp
    volumes:
      - /home/docker/homeassistant/config:/config
      - /home/docker/hass-configurator:/hass-config
    environment:
      - TZ=Europe/Moscow
```
### Настройка

В configuration.yaml /home/docker/homeassistant/config/configuration.yaml добавить
```
panel_iframe:
  configurator:
    title: Configurator
    icon: mdi:square-edit-outline
    url: http://ip:3218 # указываем IP адрес своего Home Assistant
```
