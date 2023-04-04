При желании можно собрать свой образ, что-то удалить, что-то добавить, включить нужные пакеты в сборку.

Скачиваем сборщик образа
```
git clone https://github.com/respeaker/image_builder.git
```
Внутри папки image_builder есть куча папок и скриптов и ниже. Мы можем отредактировать только 3 файла

* **respeaker.io_stable.sh** - который находятся по пути `/image_builder-master/publish/respeaker.io_stable.sh`
* **xxxxxx.conf** - который находятся по пути `/image_builder-master/configs/`
* **setup_respeaker_v2_image.sh** - который находится по пути `/image_builder-master/tools/setup_respeaker_v2_image.sh`

### Стартовый файл
Скрипт `respeaker.io_stable.sh` запускает сборку образа. Это скрипт можно подправить так как нам нужно. Можно 

Я отредактировал `respeaker.io_stable.sh` и привел к такому виду, где собирается один файл для SD. В строке `config_name="хххх"` вписываем имя конфигурационного файла. Я вписал config_name="respeaker-debian-stretch-iot-sd-custom", где `respeaker-debian-stretch-iot-sd-custom` это конфигурационный файл, в котором мы указываем устанавливаемые пакеты, логин, пароль, имя хоста. Если надо собрать образ для emmc, то тогда оставляем строки для сборки emmc и указываем нужный конфиг для сборки 

```
#!/bin/bash -e

time=$(date +%Y%m%d)
DIR="$PWD"

rev=$(git rev-parse HEAD)
branch=$(git describe --contains --all HEAD)

build_and_upload_image () {
	if [ -d ./deploy/${image_dir_name} ] ; then
		cd ./deploy/${image_dir_name}/
		echo "debug: [./setup_sdcard_v2.sh ${options}]"
		sudo ./setup_respeaker_v2_image.sh ${options}

		if [ -f ${image_name}-${size}.img ] ; then
			sudo chown debian.debian ${image_name}-${size}.img
			#sudo chown debian.debian ${image_name}-${size}.img.xz.job.txt
			bmaptool create -o ${image_name}-${size}.bmap ${image_name}-${size}.img

			xz -T0 -z -3 -v -v --verbose ${image_name}-${size}.img
			sha256sum ${image_name}-${size}.img.xz > ${image_name}-${size}.img.xz.sha256sum

		else
			echo "***ERROR***: Could not find ${image_name}-${size}.img"
		fi
	else
		echo "***ERROR***: Could not find ./deploy/${image_dir_name}"
	fi
}

keep_net_alive & KEEP_NET_ALIVE_PID=$!
echo "pid: [${KEEP_NET_ALIVE_PID}]"



# IoT ReSpeaker image
##Debian 9:
#image_name="${deb_distribution}-${release}-${image_type}-${deb_arch}-${time}"
config_name="respeaker-debian-stretch-iot-sd-custom" #Тут вписываем имя конфигурационного файла
./RootStock-NG.sh -c ${config_name}


image_dir_name="debian-9.2-iot-armhf-${time}"
image_name="respeaker-debian-9-iot-sd-${time}"
size="4gb"
options="--img-4gb ${image_name} --dtb rk3229-respeaker-v2.dtb \
--board respeaker_v2"
build_and_upload_image


sudo rm -rf ./deploy/ || true

[ -e /proc/$KEEP_NET_ALIVE_PID ] && sudo kill $KEEP_NET_ALIVE_PID

 

```


### Конфигурационный файл
Конфигурационные файлы xxxxxx.conf отвечают за установку необходимых пакетов, за настройку учетных данных, имя хоста и внешнего вида баннера

![image](https://user-images.githubusercontent.com/64090632/229293205-7531d8b0-160d-403f-af78-31b7d8eb3378.png)
![image](https://user-images.githubusercontent.com/64090632/229293235-d23f9714-5859-489a-aaf9-8823390acf9e.png)

Можем либо отредактировать один конфигурационный файл, либо создать новый. Я создаю копию конфигурационного файла, даю свое название файлу `respeaker-debian-stretch-iot-sd-custom.conf` и после чего делаю изменения.

![image](https://user-images.githubusercontent.com/64090632/229293333-d49a1489-8241-4ea6-bfaa-487bd7163d97.png)

Внутри `respeaker-debian-stretch-iot-sd-custom.conf` нас интересуют вот эти вещи

В строке `deb_include="` мы указываем какие пакеты будут установлены
![image](https://user-images.githubusercontent.com/64090632/229293530-463234bd-0535-4d6d-a4a9-3536ecfb9886.png)

В строке `deb_additional_pkgs="` мы указываем какие дополнительные пакеты будут установлены
![image](https://user-images.githubusercontent.com/64090632/229293658-70b96dd8-7047-4704-8110-c6897e7d9066.png)

Здесь мы указываем любой логин, пароль, который потом будем вводить при входе, также указываем любую информацию
![image](https://user-images.githubusercontent.com/64090632/229293762-1a8b0e75-97d2-41c9-89b1-440468360d45.png)

Можем смело менять вот эти строки на свои параметры
rfs_username="respeaker" #Логин
rfs_fullname="ReSpeaker" #Полное имя
rfs_password="12345678" #Пароль
rfs_hostname="respeakerv2" #Имя хоста
rfs_console_banner="ReSpeaker Debian Stretch" #Отображаемая информация в консоле
rfs_ssh_banner="ReSpeaker Debian Stretch" #Отображаемая информация в консоле





### chroot

Скрипты chroot находятся в папке `/image_builder-master/target/chroot/`. Здесь мы можем прописать системные параметры для нашей сборки, такие как настройка сетевой карты, звуковой карты, ssh, vnc, xrdp

![image](https://user-images.githubusercontent.com/64090632/229294652-9557f4d9-3e9c-4cd0-9aaf-9fa97e3d620a.png)
![image](https://user-images.githubusercontent.com/64090632/229294658-5f1c8669-83da-4fec-ad33-781ec8e15b9a.png)
![image](https://user-images.githubusercontent.com/64090632/229294686-087ff620-161c-4e3b-ae2b-a01ab4f01e51.png)


После того, как будут скачаны и подготовлены пакеты для установки, запустится скрипты setup_respeaker_v2_image.sh и respeaker.io-stretch.sh. Скрипт `respeaker.io-stretch.sh` можете продублировать и переименовать как угодно, главное этот скрипт прописать в конфигурационный файл, а именно в строку > chroot_script="любое имя скрипта". Я назвал скрипт `respeaker.io-divan.sh`, где я внес свои правки.


![image](https://user-images.githubusercontent.com/64090632/229294176-2d852861-a66e-4e42-ab95-bad59fa2a081.png)

В скрипте `respeaker.io-divan.sh` я отключил `setup_desktop` и `setup_x11vnc`, а также удалил связанный с ними код

![image](https://user-images.githubusercontent.com/64090632/229294425-fb40b00d-93aa-43f5-89c9-714eb0e8046a.png)
![image](https://user-images.githubusercontent.com/64090632/229294565-f25e4d91-7c2e-4c8e-86da-06fcbb085c10.png)



Когда конфигурационный файл и скрипты отредактированы, можем приступить к сборке образа.

Устанавливаем пакеты 
```
sudo apt-get install -y dosfstools git-core kpartx wget parted bmap-tools
```

### Запуск сборки образа

Переходим в папку сборщика образа image_builder
```
cd /home/respeaker/image_builder
```

> Внимание! Сборка занимает длительное время, может занимать до 120 минут, все зависит от количества пакетов

Запускаем скрипт для сборки образа
```
./publish/respeaker.io_stable.sh
```

Конец сборки выглядит так

![image](https://user-images.githubusercontent.com/64090632/229837589-86592730-1766-4aaa-bea4-9f2e4e45c04e.png)
![image](https://user-images.githubusercontent.com/64090632/229307765-da6bc3eb-e9a2-4614-8374-40fca609a147.png)


Готовый образ можно найти в папке `/home/respeaker/image_builder/deploy`

![image](https://user-images.githubusercontent.com/64090632/229307835-cf1e0831-ad19-4602-a010-70868ad01d7d.png)


Если после сборки не можете подключиться через консоль SSH, то подключитесь через Pytty выбрав serial port. не пугайтесь, если увидите черный фон, нажмите на Enter и появится окно с просьбой ввести пароль. Вся проблема в том, что не сгенерировали ключи и ключей попросту нет в папке /etc/ssh/ и поэтому мы не можем подключиться. Чтобы исправить это, необходимо сгенерировать ключи командой

```
/usr/bin/ssh-keygen -A
```

В папке /etc/ssh/ должны находиться ключи, которых после сборки почему-то нет

![image](https://user-images.githubusercontent.com/64090632/229309673-59f08bb4-c4d9-4b3a-b4ba-f785063d9f23.png)


### Источники
* [respeaker image_builder](https://github.com/respeaker/image_builder)
* [beagleboard image-builder ](https://github.com/beagleboard/image-builder)
