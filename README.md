# LalaDate — Telegram-бот знакомств

Асинхронный Telegram-проект для создания анкет, поиска людей по фильтрам и взаимных лайков. При взаимной симпатии бот создаёт мэтч. Периодические задачи пересчитывают рейтинг, Celery обрабатывает события в фоне.

**Демо:** [@LalaDateBot](https://t.me/LalaDateBot)  
**Статус:** учебный backend-проект, основные сценарии анкет и мэтчей реализованы.

## Возможности

- Регистрация и создание анкеты с городом, возрастом и предпочтениями.
- Поиск анкет с фильтрами по городу и полу.
- Лайки и автоматическое создание мэтча при взаимной симпатии.
- Рейтинг пользователей и фоновый пересчёт через Celery.
- Очередь событий на RabbitMQ, кэш и результаты задач в Redis.
- PostgreSQL с ограничениями целостности и индексами для фильтрации.
- Docker Compose для локального запуска инфраструктуры.

## Архитектура

```mermaid
flowchart LR
    U[Telegram user] --> B[aiogram bot]
    B --> DB[(PostgreSQL)]
    B --> Q[RabbitMQ events]
    Q --> W[Celery worker]
    S[Celery Beat] --> W
    W --> DB
    B <--> R[(Redis cache/results)]
```

Бот и backend используют SQLAlchemy 2 и asyncpg. Celery Worker обрабатывает события лайков и мэтчей; Celery Beat запускает периодический пересчёт рейтинга.

## Технологии

Python 3.10+, aiogram 3, SQLAlchemy 2, PostgreSQL, Redis, RabbitMQ, Celery, Docker Compose, pytest.

## Локальный запуск

1. Создайте Telegram-бота через [@BotFather](https://t.me/BotFather).
2. Скопируйте `.env.example` в `.env` и задайте `BOT_TOKEN` и `DATABASE_URL`.
3. Запустите сервисы:

   ```bash
   docker compose up -d --build
   docker compose ps
   ```

Compose поднимает PostgreSQL, Redis, RabbitMQ, Telegram bot, Celery Worker и Celery Beat. Для остановки выполните `docker compose down`; данные БД сохраняются в Docker volume.

Тесты рейтинга:

```bash
pytest
```

## Структура

```text
src/
  bot/        handlers, клавиатуры и Telegram runtime
  backend/    подключение к БД и модели
  config/     настройки окружения
  services/   кэширование, события и рейтинг
  tasks/      Celery worker, beat и задачи
 tests/       тесты расчёта рейтинга
```

## Безопасность

Настройки хранятся в локальном `.env`, который исключён через `.gitignore`. Не публикуйте токен Telegram или реальные пароли инфраструктуры. В `docker-compose.yml` приведены только локальные значения для разработки; для внешнего окружения задайте собственные секреты через переменные окружения.

## Автор

[SuperSlayQueen](https://github.com/SuperSlayQueen)
