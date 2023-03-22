Для запуска Rhasspy в Docker будем использовать Docker Stacks. Заходим в Portainer, открываем раздел Stacks, создаем новый Stacks и вставляем как есть, после запускаем и ждем запуска Home Assistant

![image](https://user-images.githubusercontent.com/64090632/227006416-4a2b3d3c-3917-49a4-9987-eaa63bac0eb6.png)
![image](https://user-images.githubusercontent.com/64090632/227008125-486f394c-18e5-4bee-ba3d-7f76a83caac4.png)


```
version: "3.8"
services:
  rhasspy:
    image: rhasspy/rhasspy
    container_name: rhasspy
    privileged: true
    network_mode: bridge
    restart: always
    ports:
      - 12101:12101
    devices:
      - /dev/snd:/dev/snd
    volumes:
      - /home/docker/rhasspy/profiles:/profiles
      - /etc/localtime:/etc/localtime:ro
    command: --user-profiles /profiles --profile ru
```