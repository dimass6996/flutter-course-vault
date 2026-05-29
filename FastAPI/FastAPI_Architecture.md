---
tags: [fastapi, python, web, async]
source_book: "Building Python Web APIs with FastAPI (Adeshina)"
difficulty: "продвинутый"
---

# FastAPI: Архитектура и основы

## Под капотом

FastAPI построен на **Starlette** (ASGI framework) и **Pydantic** (валидация данных).

### Стек:
```
FastAPI (API layer)
    ↓
Starlette (ASGI framework, routing, middleware)
    ↓
Uvicorn (ASGI server, uvloop + httptools)
    ↓
Python asyncio (event loop)
```

### Сравнение с Flask:
```python
# Flask — синхронный, WSGI
from flask import Flask
app = Flask(__name__)

@app.route('/')
def hello():
    return {'message': 'Hello'}  # Блокирует поток

# FastAPI — асинхронный, ASGI
from fastapi import FastAPI
app = FastAPI()

@app.get('/')
async def hello():
    return {'message': 'Hello'}  # Не блокирует event loop
```

### Ключевые отличия:
- **ASGI vs WSGI**: FastAPI работает на asyncio, может обрабатывать тысячи concurrent connections
- **Автодокументация**: Swagger UI (OpenAPI) генерируется автоматически
- **Type hints = валидация**: Python type hints используются для валидации запросов/ответов
- **Dependency Injection**: встроенная система DI

### Запуск:
```bash
uvicorn main:app --port 8000 --reload
# uvloop + httptools = быстрее, чем gunicorn для async
```

(Building Python Web APIs with FastAPI, глава 1)
