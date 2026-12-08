# Contributing to Zap

Спасибо за вклад в Zap. Репозиторий использует Python 3.12+, aiogram, SQLAlchemy async, Alembic, pytest, PostgreSQL и Redis в production topology.

## Локальная установка

```bash
git clone https://github.com/KornutaKM/zap.git
cd zap

python -m venv .venv
source .venv/bin/activate
# Windows PowerShell:
# .venv\Scripts\Activate.ps1

python -m pip install --upgrade pip
pip install -e ".[dev]"
```

Создайте локальный env:

```bash
cp .env.example .env
```

Для запуска Telegram-бота заполните `BOT_TOKEN`.

## Быстрая проверка перед изменениями

```bash
python -m compileall -q app
pytest -q
```

CI дополнительно проверяет:

- import smoke;
- SQLite schema migration;
- текущий Alembic head;
- PostgreSQL schema migration;
- Redis cache roundtrip;
- production bootstrap;
- Docker build.

## Запуск локально через Docker

```bash
cp .env.example .env
# заполнить BOT_TOKEN

docker compose up -d --build
```

Локальный compose использует SQLite и подходит для обычной разработки.

Production topology:

```bash
cp .env.production.example .env
docker compose -f docker-compose.prod.yml up -d --build
```

Не коммитьте реальные токены, API keys, пароли БД или provider credentials.

## Миграции БД

Схема управляется Alembic. Не добавляйте новые поля production-схемы только через ORM-модель.

После изменения схемы создайте отдельную revision и убедитесь, что:

1. новая БД поднимается с нуля;
2. существующая схема обновляется без потери данных;
3. повторный `init_db()` безопасен;
4. SQLite и PostgreSQL проходят CI.

Текущий head можно проверить:

```bash
alembic current
alembic heads
```

Применить миграции:

```bash
alembic upgrade head
```

Приложение также вызывает schema upgrade через `init_db()`.

## Правила разработки

Сохраняйте разделение слоёв:

```text
vehicle identity
→ fitment
→ commercial offers
→ procurement
→ order lifecycle
→ checkout
→ support/operator workflow
```

Не используйте цену магазина как доказательство применимости детали.

Для внешних интеграций:

- HTTPS должен быть default;
- credentials приходят только из settings/env;
- сетевые вызовы должны иметь timeout;
- временная ошибка provider-а не должна уничтожать последний подтверждённый business state;
- checkout/cancel действия должны быть явными и идемпотентными;
- deeplink fallback не должен имитировать успешный API checkout.

## Тесты

Новый business rule должен иметь regression-test.

Предпочтительно покрывать:

- pure domain/service logic обычным pytest;
- DB lifecycle отдельной временной SQLite БД;
- migration behavior отдельным schema test;
- Telegram keyboard/callback contract без реального Telegram API;
- внешние adapters без реальных credentials и network requests.

Полный локальный прогон:

```bash
python -m compileall -q app
pytest -q
docker build -t zap-bot:test .
```

## Pull Request

Перед PR:

1. обновите ветку относительно `main`;
2. запустите compile/tests;
3. добавьте migration для изменений схемы;
4. обновите README / env examples, если меняется конфигурация или пользовательский flow;
5. не включайте secrets и локальные DB-файлы.

В описании PR кратко укажите:

- что изменено;
- зачем;
- как протестировано;
- есть ли migration/config changes;
- какие внешние API assumptions используются.

Не объединяйте несвязанные продуктовые и инфраструктурные изменения в один PR без необходимости.
