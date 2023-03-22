Документация [Pixel Ring](https://github.com/respeaker/pixel_ring)

Pixel Ring это RGB светодиодное кольцо на плате

![image](https://user-images.githubusercontent.com/64090632/226912324-1a4efc51-898b-478e-b366-2403a4b56e00.png)
![image](https://user-images.githubusercontent.com/64090632/226912406-c07c1065-e6f6-4a41-9a37-4725e49a4141.png)


> Важно! Перед тем как ставить Pixel Ring, нужно убедиться, что у нас доступны GPIO. Про GPIO читаем здесь. Если GPIO у нас не отображаются, то Pixel Ring работать не будет. Запомните: Нет GPIO - не работает Pixel Ring

Здесь почти все тоже самое как в официальной инструкции, но для работы Pixel Ring нужно установить pip install setuptools-scm

```
git clone --depth 1 https://github.com/respeaker/pixel_ring.git
cd pixel_ring
pip install setuptools-scm
pip install -U -e .
```

Проверяем работу ReSpeaker Core v2.0
```
python examples/respeaker_v2_pixel_ring.py
```
или
```
python ~/pixel_ring/examples/respeaker_v2_pixel_ring.py
```

Возможно понадобиться установить
```
sudo python3 -m pip install -U pip
sudo python3 -m pip install -U setuptools
```
