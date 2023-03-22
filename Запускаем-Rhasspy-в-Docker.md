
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