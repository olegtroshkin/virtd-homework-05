# Домашнее задание к занятию 5. «Практическое применение Docker»

Fork-репозиторий: https://github.com/olegtroshkin/shvirtd-example-python

Добавленные в репозиторий файлы (ветка `main`):

| Файл | Назначение |
|---|---|
| [Dockerfile.python](https://github.com/olegtroshkin/shvirtd-example-python/blob/main/Dockerfile.python) | multistage-сборка образа приложения |
| [.dockerignore](https://github.com/olegtroshkin/shvirtd-example-python/blob/main/.dockerignore) | исключение лишних файлов из контекста сборки |
| [compose.yaml](https://github.com/olegtroshkin/shvirtd-example-python/blob/main/compose.yaml) | сервисы `web` и `db`, подключение `proxy.yaml` через `include` |
| [.gitignore](https://github.com/olegtroshkin/shvirtd-example-python/blob/main/.gitignore) | исключение `venv` и служебных файлов из git |
| [deploy.sh](https://github.com/olegtroshkin/shvirtd-example-python/blob/main/deploy.sh) | скачивание репозитория в `/opt` и запуск проекта |

Исходные файлы проекта не изменялись.

---

## Задача 0

`docker-compose` (v1) не установлен:

![docker-compose not found](img/00-docker-compose-not-found.png)

`docker compose` (плагин) установлен, версия v5.8.1 (≥ v2.24):

![docker compose version](img/00-docker-compose-version.png)

---

## Задача 1

Создан `Dockerfile.python` на базе `python:3.12-slim` с multistage-сборкой: в стадии `builder` зависимости ставятся в venv `/opt/venv`, в финальный образ копируется только готовое окружение и код (`COPY . .`). Лишние файлы отсекает `.dockerignore`.

Сборка и проверка образа — в `/app` только `main.py` и `requirements.txt`:

![build](img/01-build-dockerfile-python.png)

### 1.3* Запуск через venv (MySQL в `docker run`)

![uvicorn](img/01-venv-uvicorn-logs.png)

![curl](img/01-venv-curl.png)

### 1.4* Имя таблицы через ENV-переменную `DB_TABLE`

Изменение сделано в отдельной ветке [table-env](https://github.com/olegtroshkin/shvirtd-example-python/tree/table-env), чтобы не менять исходные файлы в `main`.

![diff](img/01-table-env-diff.png)

При `DB_TABLE=my_visits` таблица создаётся с этим именем:

![show tables](img/01-table-env-show-tables.png)

---

## Задача 2*

Создан registry `test` в Yandex Container Registry, Docker настроен через `yc container registry configure-docker`, образ собран и загружен:

![push](img/02-push.png)

![image list](img/02-image-list.png)

Сканирование на уязвимости:

![scan summary](img/02-scan-summary.png)

Отчёт сканирования:

![scan report](img/02-scan-report.png)

**Вывод:** найдено 202 уязвимости (critical — 0, high — 51, medium — 72, low — 68, undefined — 11). Все относятся к системным пакетам Debian базового образа `python:3.12-slim` (util-linux, sqlite3, systemd, ncurses, dpkg); для большинства исправленные версии пакетов ещё не выпущены. В Python-зависимостях приложения уязвимостей сканер не выявил.

---

## Задача 3

`compose.yaml` подключает `proxy.yaml` через `include`, описывает сервисы `web` (сборка из `Dockerfile.python`, IP `172.20.0.5`, `restart: always`) и `db` (`mysql:8`, IP `172.20.0.10`, `restart: on-failure`, секреты из `.env`).

Запуск проекта и проверка `curl -L http://127.0.0.1:8090`:

![compose up](img/03-compose-up-curl.png)

SQL-запрос:

![sql](img/03-sql.png)

---

## Задача 4

Проект развёрнут на ВМ в Yandex Cloud скриптом [deploy.sh](https://github.com/olegtroshkin/shvirtd-example-python/blob/main/deploy.sh): репозиторий клонируется в `/opt/shvirtd-example-python`, проект запускается через `docker compose up -d --build`.

![deploy.sh](img/04-deploy-sh.png)

Проверка `http://153.51.189.153:8090` через check-host.net:

![check-host](img/04-check-host.png)

SQL-запрос на сервере — в таблице `requests` внешние IP узлов check-host, т.е. трафик прошёл цепочку Internet → Nginx → HAProxy → FastAPI → MySQL:

![sql server](img/04-sql.png)

### 4.5* Remote SSH context

![docker context](img/04-docker-context.png)

---

## Задача 6

С помощью dive найден слой, в который добавлен `/bin/terraform` (digest `sha256:a5bd57a1e164...`):

![dive](img/06-dive.png)

Образ сохранён через `docker save`, из архива найден слой с `bin/terraform` и извлечён бинарник. Хеш распакованного слоя совпадает с digest из dive:

![docker save](img/06-docker-save-extract.png)

Бинарник скопирован на локальную машину:

![scp](img/06-scp.png)
