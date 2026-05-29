---
tags: [docker, devops, containers]
source_book: "Building Python Web APIs with FastAPI (Adeshina)"
difficulty: "продвинутый"
---

# Docker: Контейнеризация

## Основы для Flutter/FastAPI разработчика

### Что такое Docker:
**Контейнер** — изолированное окружение с приложением и всеми зависимостями. В отличие от виртуальной машины, контейнер делит ядро ОС с хостом.

### Сравнение:
```
VM:                     Container:
┌──────────────┐        ┌──────────────┐
│  App A  App B │        │  App A  App B │
│  Bins/Libs    │        │  Bins/Libs    │
│  Guest OS     │        │  Container    │
│  Hypervisor   │        │  Runtime      │
│  Host OS      │        │  Host OS      │
└──────────────┘        └──────────────┘
  ~GB, минуты запуска      ~MB, секунды
```

### Dockerfile — инструкция сборки:
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Docker Compose — мультиконтейнер:
```yaml
version: '3.8'
services:
  api:
    build: .
    ports:
      - "8000:8000"
    depends_on:
      - db
  db:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: secret
```

### Основные команды:
```bash
docker build -t myapp .        # Собрать образ
docker run -p 8000:8000 myapp  # Запустить контейнер
docker compose up -d            # Запустить мультиконтейнер
docker compose down             # Остановить
docker logs <container>         # Логи
docker exec -it <container> sh # Войти в контейнер
```

### Зачем Flutter-разработчику:
- Бэкенд (FastAPI) в контейнере = одинаково работает везде
- БД (PostgreSQL/MongoDB) в контейнере = не надо ставить локально
- CI/CD: тесты в чистом окружении

(Building Python Web APIs with FastAPI, глава 1, 9)
