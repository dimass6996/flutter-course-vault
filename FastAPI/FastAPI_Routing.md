---
tags: [fastapi, python, routing, http]
source_book: "Building Python Web APIs with FastAPI (Adeshina)"
difficulty: "продвинутый"
---

# Routing в FastAPI

## APIRouter и модульность

### Базовый роутинг:
```python
from fastapi import FastAPI
app = FastAPI()

@app.get("/items/{item_id}")
async def read_item(item_id: int, q: str = None):
    # item_id — path parameter (int благодаря type hint)
    # q — query parameter (опциональный)
    return {"item_id": item_id, "q": q}
```

### APIRouter — модульная организация:
```python
# routes/users.py
from fastapi import APIRouter
user_router = APIRouter()

@user_router.get("/users")
async def get_users(): ...

# main.py
from routes.users import user_router
app = FastAPI()
app.include_router(user_router, prefix="/api/v1")
```

### Сравнение с Flask Blueprints:
```python
# Flask — Blueprints
from flask import Blueprint
users_bp = Blueprint('users', __name__)
app.register_blueprint(users_bp, url_prefix='/api')

# FastAPI — APIRouter (аналогично, но async)
app.include_router(user_router, prefix="/api")
```

### Path vs Query parameters:
```python
# Path — обязательный, часть URL
@app.get("/users/{user_id}")
async def get_user(user_id: int): ...

# Query — опциональный, после ?
@app.get("/users/")
async def list_users(skip: int = 0, limit: int = 100): ...
# GET /users/?skip=0&limit=10

# Request body — через Pydantic модель
@app.post("/users/")
async def create_user(user: UserCreate): ...
```

### Автоматическая документация:
FastAPI автоматически генерирует:
- **Swagger UI** на `/docs`
- **ReDoc** на `/redoc`
- **OpenAPI JSON** на `/openapi.json`

(Building Python Web APIs with FastAPI, глава 2)
