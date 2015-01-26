Остановка низкоуровневых сообщений в консоли

В файле /etc/sysctl.conf раскоментировать строчку
    kernel.printk = 3 4 1 3

Изменение шрифта консоли

# dpkg-reconfigure console-setup
