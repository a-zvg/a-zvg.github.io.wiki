##### Настройка Avast
###### Отключение Win32: Evo-Gen
В файле `C:\Documents and Settings\All Users\Application Data\AVAST Software\Avast\avast5.ini` в секцию `[Scanner]` дописать параметр `DisableEvogen=1`.

##### Настройка Chromium
###### Смена пользовательской директории
К запуску браузера добавить опцию `--user-data-dir=[Путь]`, где `Путь` - путь к директории `User Data`.
###### Добавление Flash Player плагина
  - скачать PPAPI версию плагина для Chromium;
  - к запуску браузера добавить опцию `--ppapi-flash-path=[Путь]`, где `Путь` - путь к dll библиотеке `pepflashplayer*.dll`;
  - убедится в успешном подключении плагина на странице `chrome://plugins`.