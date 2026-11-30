# Dating Bot

Telegram-бот знакомств на **Python, aiogram и FastAPI**. Пользователь заполняет анкету, настраивает фильтры и просматривает подходящие профили. Когда лайк взаимный, бот отправляет уведомление обоим участникам.

[![Bot CI](https://github.com/ArrrinaY/tech_2026/actions/workflows/bot-service-ci.yml/badge.svg)](https://github.com/ArrrinaY/tech_2026/actions/workflows/bot-service-ci.yml)
[![Profile API CI](https://github.com/ArrrinaY/tech_2026/actions/workflows/profile-service-ci.yml/badge.svg)](https://github.com/ArrrinaY/tech_2026/actions/workflows/profile-service-ci.yml)

## Возможности

- Анкеты с фотографиями, интересами и предпочтениями поиска.
- Лента с лайками, пропусками и суперлайками. Для выдачи используется кеш Redis.
- Ранжирование по заполненности анкеты и истории взаимодействий.
- Уведомления о взаимных лайках через RabbitMQ и отдельный обработчик событий.

## Архитектура

```mermaid
flowchart LR
    U["Пользователь Telegram"] <--> B["Bot Service · aiogram"]
    B <-->|HTTP| P["Profile Service · FastAPI"]
    P --> DB[("PostgreSQL")]
    P --> R[("Redis")]
    P --> M[("MinIO")]
    P -->|match.created| MQ["RabbitMQ"]
    MQ --> E["Event Consumer"]
    E -->|Уведомление о мэтче| U
```

Celery пересчитывает рейтинги и прогревает кеш ленты. Celery Beat ставит периодические задачи в очередь. RabbitMQ также передаёт событие `match.created` обработчику уведомлений. Подробности и схема данных есть в [архитектуре](docs/architecture.md) и [описании сервисов](docs/services.md).

## Локальный запуск

Нужны **Python 3.11**, **Docker Compose** и токен Telegram-бота от BotFather. Команды ниже выполняются из корня репозитория в PowerShell.

### 1. Настройте окружение и запустите инфраструктуру

```powershell
Copy-Item project/.env.example project/.env
# Впишите свой BOT_TOKEN в project/.env.
docker compose --env-file project/.env -f project/docker-compose.yml up -d
docker compose --env-file project/.env -f project/docker-compose.yml ps
```

Compose запускает PostgreSQL, Redis, RabbitMQ, MinIO и обработчик уведомлений. `project/.env` исключён из Git. Используйте эту конфигурацию на локальной машине: Compose публикует порты инфраструктуры, а учётные данные в шаблоне предназначены для разработки.

### 2. Установите зависимости и запустите API

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r project/src/common/requirements.txt -r project/src/profile_service/requirements.txt -r project/src/bot_service/requirements.txt
$env:PYTHONPATH = "project/src"
.\.venv\Scripts\python.exe -m uvicorn profile_service.main:app --host 127.0.0.1 --port 8201
```

Оставьте терминал открытым. [Swagger](http://127.0.0.1:8201/docs) показывает маршруты анкет, ленты и мэтчей. Метрики доступны на [`/metrics`](http://127.0.0.1:8201/metrics).

### 3. Запустите бота во втором терминале

```powershell
$env:PYTHONPATH = "project/src"
.\.venv\Scripts\python.exe -m bot_service.main
```

В Telegram отправьте `/start`. Затем `/fill` открывает анкету, `/search` — ленту, `/matches` — список совпадений. Для периодических задач используйте отдельные процессы Celery Worker и Beat с приложением `profile_service.celery_app:celery_app`. На Windows для Worker можно использовать пул `solo`.

## Тесты

```powershell
$env:PYTHONPATH = "project/src"
.\.venv\Scripts\python.exe -m pytest project/src/profile_service/tests project/src/bot_service/tests -q
```

Тесты проверяют расчёт рейтинга и работу клиента бота с API. Для запросов клиента используется подмена HTTP-транспорта, поэтому тестам не нужен токен Telegram. GitHub Actions запускает проверки API и бота отдельно. [Ручная проверка](docs/MANUAL_TESTING.md) · [Нагрузочный сценарий JMeter](project/load-tests/README.md)

## Структура

| Путь | Назначение |
|---|---|
| [project/src/bot_service](project/src/bot_service) | Команды Telegram и клиент Profile API |
| [project/src/profile_service](project/src/profile_service) | REST API, выдача анкет, рейтинг и задачи Celery |
| [project/src/event_consumer](project/src/event_consumer) | Уведомления о мэтчах |
| [project/src/common](project/src/common) | Модели, подключения, конфигурация и метрики |
| [tasks](tasks) | Отдельные учебные задания |
