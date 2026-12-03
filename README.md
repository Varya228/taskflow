# TaskFlow

[![CI](https://github.com/Varya228/taskflow/actions/workflows/ci.yml/badge.svg)](https://github.com/Varya228/taskflow/actions/workflows/ci.yml)
TaskFlow - учебный REST API на Flask для управления задачами. Задачи группируются по проектам, к ним можно оставлять комментарии, а пользователи регистрируются и входят с паролем, который хранится в виде bcrypt-хеша.

## Возможности

- Задачи: создание, просмотр, изменение и удаление (статусы `open`, `in_progress`, `done`)
- Проекты и список задач проекта
- Комментарии к задачам
- Регистрация и вход пользователей (`/auth/register`, `/auth/login`)
- Единые JSON-ответы об ошибках (404, 500) и журнал `app.log`

## Установка

```bash
git clone https://github.com/Varya228/taskflow.git
cd taskflow
python -m venv venv
```

Активация окружения:

```bash
# Windows (PowerShell)
venv\Scripts\Activate.ps1

# Windows (Git Bash)
source venv/Scripts/activate

# Linux / macOS
source venv/bin/activate
```

Установка зависимостей:

```bash
python -m pip install -r requirements.txt
```

## Запуск

Из корня проекта, с активным окружением:

```bash
python backend/app.py
```

Сервер будет доступен по адресу `http://127.0.0.1:5000`. База данных SQLite создаётся автоматически в `backend/instance/`. Проверка: `GET http://127.0.0.1:5000/tasks`.

## API

Описание маршрутов, примеры запросов и коды ответов: [docs/API.md](docs/API.md).

## CI

Проверки (`compileall` и `flake8`) запускаются на каждый push и pull request: [вкладка Actions](https://github.com/Varya228/taskflow/actions).
