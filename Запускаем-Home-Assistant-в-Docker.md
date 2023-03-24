Для запуска Home Assistant в Docker будем использовать Docker Stacks. Заходим в Portainer, открываем раздел Stacks, создаем новый Stacks и вставляем как есть, после запускаем и ждем запуска Home Assistant

![image](https://user-images.githubusercontent.com/64090632/227006416-4a2b3d3c-3917-49a4-9987-eaa63bac0eb6.png)
![image](https://user-images.githubusercontent.com/64090632/227006495-fd8edc9f-bc6f-4353-96f0-fb759803bcce.png)
![image](https://user-images.githubusercontent.com/64090632/227006593-5f16d5d1-fadb-4f90-8018-e6b5ad6488bd.png)


```
version: "3.8"
services:
  homeassistant:
    container_name: home-assistant
    image: homeassistant/home-assistant:stable
    privileged: true
    network_mode: bridge
    restart: unless-stopped
    ports:
      - 8123:8123
    devices:
      - /dev/ttyACM0:/dev/ttyACM0
    volumes:
      - /etc/localtime:/etc/localtime:ro
      - /home/docker/homeassistant/config:/config
      - /home/docker/homeassistant/media:/media
      - /root/.ssh:/root/.ssh
    environment:
      - TZ=Europe/Moscow
```