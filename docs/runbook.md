# Runbook

## Start locally / Локално стартиране

```bash
pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 9000
```

## Check that it works / Проверка, че работи

Отворете `http://localhost:9000/health` или изпълнете:

```bash
curl -i http://localhost:9000/health
```

Трябва да получите HTTP статус `200 OK` и JSON отговор за състоянието на услугата.

## Run the tests / Тестове

```bash
pip install -r requirements-dev.txt
pytest
```

## When something breaks / Когато нещо се счупи

1. Проверете дали процесът на услугата работи и дали порт `9000` не е зает (`ss -tulpn | grep 9000`).
2. Прегледайте логовете в терминала за грешки при стартиране или липсващи зависимости.
3. Изпълнете `curl -i http://localhost:9000/health` и `pytest`, за да локализирате проблема.
