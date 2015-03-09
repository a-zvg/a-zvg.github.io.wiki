[Ubuntu Core rootfs](https://wiki.ubuntu.com/Core) - минимальная корневая ФС для построения системы, использующей репозитории пакетов Ubuntu.

##### Начальная установка
Для установки системы необходимы:
  - Ubuntu Core rootfs
  - Ядро Linux
  - Загрузчик

1. [Скачать](http://cdimage.ubuntu.com/ubuntu-core/releases/) образ rootfs для целевой системы (amd64, i386, armhf, …)
2. На целевом диске создать раздел, отформатировать его в `ext4` и смонтировать в `/mnt/`
3. Распоковать образ в `/mnt/`
4. Подготовка к `chroot`:
  - `# cp /etc/resolv.conf /mnt/etc/resolv.conf` для работы DNS
  - настроить путь к репозиториям в `/mnt/etc/apt/sources.list`, для старых дистрибутивов использовать сервер `http://old-releases.ubuntu.com/`
  - `# for f in dev dev/pts proc sys; do mount --bind /$f /mnt/$f; done`
5. `# chroot /mnt/`
6. `# passwd` для установки пароля `root`
7. `# apt-get update && apt-get upgrade` для обновления пакетов ситемы
8. `# apt-get install linux-image-generic` для установки ядра и загрузчика
9. `# apt-get install ubuntu-minimal` для установки минимально необходимых утилит
10. `# apt-get clean` для удаления кэша apt-get
11. Выход из `chroot`
  - `# exit`
  - `# for f in dev/pts dev proc sys; do umount /mnt/$f; done`

##### Настройка системы
###### Остановка низкоуровневых сообщений в консоли
В файле `/etc/sysctl.conf` раскоментировать строчку
  > kernel.printk = 3 4 1 3

###### Отключение затухания экрана
- добавить параметр ядра `consoleblank=0` в `GRUB_CMDLINE_LINUX_DEFAULT` файла `/etc/default/grub`
- `# update-grub`

###### Настройка сети
`# apt-get install iw wpasupplicant`

- `# iw dev` для определения имени интерфейса беспроводного модуля
- `# iw имя_интерфейса scan | less` для получить список доступных беспроводных сетей (SSID)
- `# wpa_supplicant -B -i имя_интерфейса -c <(wpa_passphrase желаемая_SSID пароль_к_сети) && dhclient имя_интерфейса` для подключения к сети
- `pkill dhclient && pkill wpa_supplicant` для отключения от сети
- `iw имя_интерфейса link` для получения статуса беспроводного интерфейса

###### Русская кодировка
1. `# dpkg-reconfigure console-setup`
2. Выбрать кодировку (character set): `. Combined - Latin; Slavic Cyrillic; Greek`
3. `# locale -a` для получения списка доступных локалей
4. `# update-locate LANG=C.UTF-8`
5. Перелогиниться

P.S. Для локализации консоли добавить:

1. `# locale-gen ru_RU.UTF-8` для генерации русской локали
3. `# update-locate LANG=ru_RU.UTF-8`
4. Перелогиниться

###### Раскладка клавиатуры
- командой `showkey` определить конечный набор клавиш клавиатуры
- в соответствии отредактировать файл `/etc/console-setup/cached.kmap.gz`
- необходимые комбинации клавиш указываются там же, используя модификаторы, которым соответствует расположение значения клавиши относительно ее кода (http://manpages.ubuntu.com/manpages/karmic/man5/keymaps.5.html)
- `loadkeys` для загрузки указанной раскладки клавиатуры

P.S. файл `/etc/mc/mc.keymap` для изменения комбинаций клавиш в Midnight Commander

###### Установка X и Awesome
`# apt-get install xorg awesome`

###### Звук
  - `# apt-get install alsa-base pulseaudio`
  - `# cp -f ChromeOS:/usr/share/alsa/ucm/DAISY-I2S/* /usr/share/alsa/ucm/DAISY-I2S/`
  - `# alsaucm -c DAISY-I2S`
  - создать файл `/etc/asound.conf` для использования pulseaudio по умолчанию следующего содержания:
```
pcm.pulse { type pulse }
ctl.pulse { type pulse }
pcm.!default { type pulse }
ctl.!default { type pulse }
```