# OmniDB PL/pgSQL Debugger

## Сборка

```bash
git clone https://github.com/OmniDB/plpgsql_debugger
```
В `compile.sh` указать компилятору пути к заголовочным файлам postgresql и указать линковщику путь к библиотекам postgresql (опцией `-L`)

```bash
./compile.sh
PATH=$PATH:/home/user/r602_pki_service_2/_result/postgresql/bin/ make install
```

## После сборки

Добавить `omnidb_plpgsql_debugger` в `shared_preload_libraries` файла postgresql.conf.

Перезапустить postgresql и выполнить:

```bash
psql -d <database> -c 'CREATE EXTENSION omnidb_plpgsql_debugger'
```
Дать права пользователю к отладочным функциям omnidb:

```bash
psql -d <database> -c 'GRANT ALL ON SCHEMA omnidb TO <user>; GRANT ALL ON ALL TABLES IN SCHEMA omnidb TO <user>;'
```
