# BizBot

Telegram-бот для автоматизации записи клиентов (барбершопы / студии) с постепенным развитием до AI-ассистента бизнеса.

## Стек (в разработке)

- Python 3.14, `uv`, `Ruff`, `pre-commit`
- Далее по плану: `asyncio`, `aiogram 3`, PostgreSQL + SQLAlchemy 2.0 + Alembic, Redis, FastAPI, Docker, n8n, LLM / RAG

## Быстрый старт

```powershell
uv sync
uv run bizbot
```

## Проверка кода

```powershell
uv run ruff check .
uv run ruff format --check .
```