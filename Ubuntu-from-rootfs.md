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
###### Русская кодировка
1. `# dpkg-reconfigure console-setup`
2. Выбрать кодировку (character set): `. Combined - Latin; Slavic Cyrillic; Greek`
3. `# update-locate LANG=C.UTF-8`
4. Перелогиниться

P.S. Для локализации консоли добавить:

1. `# locale-gen ru_RU.UTF-8` для генерации русской локали
3. `# update-locate LANG=ru_RU.UTF-8`
4. Перелогиниться

###### Остановка низкоуровневых сообщений в консоли
В файле `/etc/sysctl.conf` раскоментировать строчку
  > kernel.printk = 3 4 1 3