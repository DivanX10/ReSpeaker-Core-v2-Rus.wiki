Установить Home Assistant на Debian 10 по официальной документации оказалось не так просто, так как есть свои нюансы и я поделюсь как можно на ReSpeaker установить Home Assistant. На ReSpeaker нельзя установить Home Assistant последней версии из-за того, что на Debian 10 пакет rustc имеет версию 1.41 и не соответствует требованиям Home Assistant, а для установки Home Assistant требуется rustc 1.48, отсюда и возникает проблема с установкой Home Assistant последней версии. Поэтому мы можем использовать ту версию Home Assistant, где требуется пакет не выше rustc 1.41


Когда ставил Home Assistant последней версии на Debian 10, то получал вот такую ошибку

```
Python: 3.9.1
платформа: Linux-4.4.138-respeaker-r0-armv7l-with-glibc2.28
количество пунктов: n/a
setuptools: 67.6.1
setuptools_rust: 1.5.2
rustc: 1.41.1
============================= ПОМОЩЬ В ОТЛАДКЕ=============================

ошибка: Rust 1.41.1 не соответствует требованиям расширения >=1.48.0
[конец вывода]

          =============================DEBUG ASSISTANCE=============================
          If you are seeing a compilation error please try the following steps to
          successfully install cryptography:
          1) Upgrade to the latest pip and try again. This will fix errors for most
             users. See: https://pip.pypa.io/en/stable/installing/#upgrading-pip
          2) Read https://cryptography.io/en/latest/installation/ for specific
             instructions for your platform.
          3) Check our frequently asked questions for more information:
             https://cryptography.io/en/latest/faq/
          4) Ensure you have a recent Rust toolchain installed:
             https://cryptography.io/en/latest/installation/#rust

          Python: 3.9.1
          platform: Linux-4.4.138-respeaker-r0-armv7l-with-glibc2.28
          pip: n/a
          setuptools: 67.6.1
          setuptools_rust: 1.5.2
          rustc: 1.41.1
          =============================DEBUG ASSISTANCE=============================
```


