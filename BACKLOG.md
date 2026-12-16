# Backlog

- Добавить ограничение: проверка и добавление нового snapshot не чаще 1 раза в сутки.
- Прод на `lab-server`: реальный каталог проекта — `/opt/vps-test-eurobyte/var/www/repo-pulse`, а сайт отдаёт `/opt/repo-pulse-preview/index.html` (его собирает `/home/adlab/bin/repo-pulse-update.sh`: `report.next.html` → `mv` в `index.html`). Файл `report.html` в каталоге проекта — огрызок старой схемы, его никто не читает.
- nginx на сервере смотрел в несуществующий `/var/www/repo-pulse` → 404 на всех путях, включая `/` и `/index.html`. `nginx -T` печатает конфиг в stderr — искать через `2>&1`, иначе grep молчит.
- `.env` на сервере содержит старые пути `PULSE_DB=/var/www/repo-pulse/...`, `PULSE_REPORT=/var/www/repo-pulse/...`; скрипт их переопределяет через `export`, но ручной запуск без скрипта упадёт.
- Ручное обновление прода: `bash /home/adlab/bin/repo-pulse-update.sh` — скрипт сам делает `git pull --ff-only`, снапшот, отчёт и атомарную замену `index.html`. Cron (03:00) подхватывает новый коммит сам, но не чаще раза в сутки.
- venv на сервере — `.venv-test` (используется скриптом), `.venv` — симлинк на `/usr/bin/python3` без зависимостей.
- `deploy.md` и `notes.md` описывают старую схему (путь `/var/www/repo-pulse`, cron через `.venv/bin/python main.py all`, отчёт в `report.html`) — переписать под фактический хост и `repo-pulse-update.sh`.
- График звёзд в модалке: `select_star_history()` брал все снапшоты за день → дубли `date_index` и график схлопывался в вертикальную линию. Починено в SQL (последний снапшот на пару repo+дата).
