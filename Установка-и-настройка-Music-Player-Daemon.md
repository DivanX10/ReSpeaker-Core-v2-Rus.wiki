### Установка

Предварительно обновим пакеты
```
sudo apt update && sudo apt upgrade -y
```

Установить пакет mpd
```
sudo apt install -y mpd
```

### Настройка
Сделаем копию mpd.conf
```
sudo mkdir -p /home/backup/mpd
cp /etc/mpd.conf /home/backup/mpd
```

Создадим папки: music, playlists
```
sudo mkdir -p /home/mpd/music /home/mpd/playlists
```

Создадим файлы: tag_cache, pid, state, sticker.sql
```
sudo touch /home/mpd/music /home/mpd/playlists /home/mpd/tag_cache /home/mpd/pid /home/mpd/state /home/mpd/sticker.sql
```

Удалим все содержимое в mpd.conf
```
sudo echo > /etc/mpd.conf
```

Настройка конфигурации mpd.conf
```
sudo nano /etc/mpd.conf
```

***

Рабочие конфигурации для работы MPD. Ниже варианты на выбор

<details>
  <summary>Вариант 1. Настройка для ALSA. Пути к /var/lib/mpd и пользователь mpd</summary>
  

```
music_directory			"/var/lib/mpd/music"
playlist_directory		"/var/lib/mpd/playlists"
db_file				"/var/lib/mpd/tag_cache"
log_file			"/var/log/mpd/mpd.log"
pid_file			"/run/mpd/pid"
state_file			"/var/lib/mpd/state"
sticker_file			"/var/lib/mpd/sticker.sql"
user				"mpd"
bind_to_address			"0.0.0.0"
port				"6600"
filesystem_charset		"UTF-8"


decoder {
        plugin		"wildmidi"
        enabled		"no"
        #config_file	"/etc/timidity/timidity.cfg"
}

audio_output {
	type		"alsa"
	name		"SeeedVoicecard"
	device		"hw:0,1"
	mixer_type      "software"
	mixer_device	"default"
	mixer_control	"Playback"
}
```
  
</details>

<details>
  <summary>Вариант 2. Настройка для ALSA. Пути к /home/mpd/ и пользователь root</summary>
  

```
music_directory			"/home/mpd/music"
playlist_directory		"/home/mpd/playlists"
db_file				"/home/mpd/tag_cache"
log_file			"/home/mpd/mpd.log"
pid_file			"/home/mpd/pid"
state_file			"/home/mpd/state"
sticker_file			"/home/mpd/sticker.sql"
user				"root"
group				"root"
bind_to_address			"0.0.0.0"
port				"6600"
filesystem_charset		"UTF-8"

decoder {
        plugin		"wildmidi"
        enabled		"no"
        #config_file	"/etc/timidity/timidity.cfg"
}

audio_output {
	type		"alsa"
	name		"SeeedVoicecard"
	device		"hw:0,1"
	mixer_type      "software"
	mixer_device	"default"
	mixer_control	"Playback"
}
```
  
</details>


<details>
  <summary>Вариант 3. Настройка для PulseAudio. Пути к /home/mpd/ и пользователь root</summary>
  

```
music_directory			"/home/mpd/music"
playlist_directory		"/home/mpd/playlists"
db_file				"/home/mpd/tag_cache"
log_file			"/home/mpd/mpd.log"
pid_file			"/home/mpd/pid"
state_file			"/home/mpd/state"
sticker_file			"/home/mpd/sticker.sql"
user				"root"
group				"root"
bind_to_address			"0.0.0.0"
port				"6600"
filesystem_charset		"UTF-8"

decoder {
        plugin		"wildmidi"
        enabled		"no"
        #config_file	"/etc/timidity/timidity.cfg"
}


audio_output {
        type            "pulse"
        name            "SeeedVoicecard"
        mixer_type      "software"
        mixer_control   "Master"
        mixer_device    "default"
}

```
  
</details>

***

### Команды

Запустить MPD
```
sudo systemctl start mpd
```
Остановить MPD
```
sudo systemctl stop mpd
```
Перезапустить MPD
```
sudo systemctl restart mpd
```
Посмотреть статус MPD
```
sudo systemctl status mpd
```


### Если решили удалить MPD

Удалить пакет mpd
```
sudo apt remove mpd
sudo apt autoclean && sudo apt autoremove
```

или удалить конфигурацию mpd, данные и все его зависимости
```
sudo apt-get -y autoremove --purge mpd
```


