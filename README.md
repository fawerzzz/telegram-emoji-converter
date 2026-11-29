# Telegram Emoji Converter

Telegram-бот, который превращает обычные стикеры в custom emoji. Пользователь присылает стикер или ссылку на целый стикерпак, бот приводит файлы к формату Telegram для эмодзи и собирает персональный эмодзи-пак.

## Возможности

- Конвертация одного стикера: статичного (WEBP), видео (WEBM) и анимированного (TGS)
- Импорт целого стикерпака командой `/convert_pack <ссылка>`
- Персональный пак для каждого пользователя, название задаётся командой `/set_pack_title <название>`
- Автоматическое сжатие под лимиты Telegram: статика до 128 КБ, видео до 256 КБ, TGS до 3 МБ
- Fallback для анимированных стикеров: если Telegram отклоняет TGS, бот рендерит его в WEBM через `lottie_convert` и `ffmpeg`

## Стек

- Python 3.13, aiogram
- Pillow, ffmpeg, CairoSVG и lottie для конвертации
- PostgreSQL 16
- Docker, Docker Compose
- Kubernetes

## Команды бота

| Команда | Что делает |
|---------|------------|
| `/start`, `/help` | Справка |
| `/convert_pack <ссылка>` | Импортирует весь стикерпак |
| `/set_pack_title <название>` | Меняет название пака |

## Структура

| Путь | Назначение |
|------|------------|
| `app/main.py` | Обработчики команд и стикеров, запуск бота |
| `app/converter.py` | Конвертация стикеров (Pillow, ffmpeg, lottie) |
| `app/storage.py` | Работа с PostgreSQL |
| `Dockerfile` | Образ на `python:3.13-slim` с ffmpeg и cairo |
| `docker-compose.yaml` | Бот и PostgreSQL с healthcheck и volume |
| `k8s/` | Deployment, Postgres, Service и пример секрета |
| `.env.example` | Шаблон переменных окружения |

## Запуск через Docker Compose

1. Получить токен у [@BotFather](https://t.me/BotFather).
2. Создать `.env` на основе шаблона и заполнить значения:
   ```bash
   cp .env.example .env
   ```
3. Запустить:
   ```bash
   docker compose up -d --build
   ```

Остановка: `docker compose down` (данные сохраняются в volume `db-data`).

## Запуск в Kubernetes

1. Создать namespace: `kubectl create namespace converter`
2. Скопировать `k8s/secret.example.yaml` и подставить свои значения.
3. Применить манифесты: `kubectl apply -f k8s/`
4. Проверить: `kubectl get pods -n converter`