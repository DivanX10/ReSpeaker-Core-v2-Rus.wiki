Для запуска Rhasspy в Docker будем использовать Docker Stacks. Заходим в Portainer, открываем раздел Stacks, создаем новый Stacks и вставляем как есть, после запускаем и ждем запуска Rhasspy

![image](https://user-images.githubusercontent.com/64090632/227006416-4a2b3d3c-3917-49a4-9987-eaa63bac0eb6.png)
![image](https://user-images.githubusercontent.com/64090632/227008125-486f394c-18e5-4bee-ba3d-7f76a83caac4.png)


```
version: "3.8"
services:
  rhasspy:
    image: rhasspy/rhasspy:2.5.11
    container_name: rhasspy
    network_mode: bridge
    restart: unless-stopped
    ports:
      - 12101:12101
    devices:
      - /dev/snd:/dev/snd
    volumes:
      - /etc/localtime:/etc/localtime:ro
      - /home/docker/rhasspy/profiles:/profiles
    command: --user-profiles /profiles --profile ru
```