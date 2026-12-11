# Runbook

## Start locally / Локално стартиране

```bash
pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

## Check that it works / Проверка, че работи

Отворете `http://localhost:8000/health` или изпълнете:

```bash
curl -i http://localhost:8000/health
```

Трябва да получите HTTP статус `200 OK` и JSON отговор за състоянието на услугата.

## Run the tests / Тестове

```bash
pip install -r requirements-dev.txt
pytest
```

## When something breaks / Когато нещо се счупи

1. Проверете дали процесът на услугата работи и дали порт `8000` не е зает (`ss -tulpn | grep 8000`).
2. Прегледайте логовете в терминала за грешки при стартиране или липсващи зависимости.
3. Изпълнете `curl -i http://localhost:8000/health` и `pytest`, за да локализирате проблема.

## Стартиране с Docker

Изграждане на образа:
```bash
docker build -t notes-api:0.3.0 .
```

Стартиране на контейнера във фонов режим:
```bash
docker run -d --name notes-api -p 8000:8000 notes-api:0.3.0
```

Преглед на логовете и здравния статус:
```bash
docker logs -f notes-api
docker inspect --format "{{.State.Health.Status}}" notes-api
```

Спиране и премахване на контейнера:
```bash
docker stop notes-api && docker rm notes-api
```

## Стартиране с Compose

Стартиране на приложението и базата данни във фонов режим (с изграждане на образа):
```bash
docker compose up -d --build
```

Проверка на статуса на услугите:
```bash
docker compose ps
```

Преглед на логовете на приложението или базата данни:
```bash
docker compose logs -f app
docker compose logs db
```

Стартиране с допълнителния инструмент Adminer (профил `tools`):
```bash
docker compose --profile tools up -d
```

Спиране на услугите:
- `docker compose down` — спира и премахва контейнерите и мрежата, но **запазва** именувания volume `pgdata` и данните в базата.
- `docker compose down -v` — спира контейнерите и **изтрива включително volumes** (`-v`), при което всички записи в базата данни се изчистват.
