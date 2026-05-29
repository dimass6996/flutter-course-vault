---
tags: [fastapi, python, di, dependency-injection]
source_book: "Building Python Web APIs with FastAPI (Adeshina)"
difficulty: "продвинутый"
---

# Dependency Injection в FastAPI

## Встроенная система DI

FastAPI имеет мощную систему **Dependency Injection** — одну из его killer features.

### Зачем:
- Переиспользование логики (подключение к БД, аутентификация)
- Тестируемость (легко подменить зависимости)
- Чистый код (убираем boilerplate из handlers)

### Как работает:
```python
from fastapi import Depends

# Зависимость — обычная функция
async def get_db():
    db = Database()
    try:
        yield db  # yield = generator-based dependency
    finally:
        await db.close()

# Использование
@app.get("/items/")
async def read_items(db: Database = Depends(get_db)):
    return await db.get_items()
```

### Сравнение с другими подходами:
```python
# Python (без DI framework) — ручное управление
def get_items():
    db = create_db_connection()  # Привязано к реализации
    return db.query(Item)

# FastAPI — DI через Depends
def get_items(db = Depends(get_db)):  # Легко подменить в тестах
    return db.query(Item)

# Spring (Java) — @Autowired
# Angular — constructor injection
```

### Класс как зависимость:
```python
class CommonQueryParams:
    def __init__(self, q: str = None, skip: int = 0, limit: int = 100):
        self.q = q
        self.skip = skip
        self.limit = limit

@app.get("/items/")
async def read_items(params: CommonQueryParams = Depends()):
    # FastAPI создаст экземпляр CommonQueryParams из query params
    ...
```

### Sub-dependencies:
```python
async def get_token_header(x_token: str = Header()):
    if x_token != "fake-token":
        raise HTTPException(status_code=400)

async def get_current_user(token: str = Depends(get_token_header)):
    return decode_user(token)

@app.get("/users/me", dependencies=[Depends(get_current_user)])
async def read_users_me():
    ...
```

(Building Python Web APIs with FastAPI, глава 5, 7)
