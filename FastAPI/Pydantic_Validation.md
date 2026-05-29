---
tags: [fastapi, python, pydantic, validation]
source_book: "Building Python Web APIs with FastAPI (Adeshina)"
difficulty: "продвинутый"
---

# Pydantic в FastAPI

## Валидация данных через типы

Pydantic — библиотека валидации данных, основанная на Python type hints.

### Сравнение с dataclasses:
```python
# Python dataclass — просто контейнер
from dataclasses import dataclass
@dataclass
class User:
    name: str
    age: int
    # Нет валидации! user = User(name=123, age="old") пройдёт

# Pydantic — валидация + сериализация
from pydantic import BaseModel, Field
class User(BaseModel):
    name: str = Field(..., min_length=2, max_length=50)
    age: int = Field(..., ge=0, le=150)
    email: str = Field(..., regex=r'^[\w\.-]+@[\w\.-]+\.\w+$')
    
# user = User(name="A", age=-1, email="bad") → ValidationError!
```

### Под капотом:
Pydantic использует **Rust** (pydantic-core) для валидации. Скорость: ~5-50x быстрее чистого Python.

### Модель ответа (response_model):
```python
class UserResponse(BaseModel):
    id: int
    name: str
    # password НЕ включён — не уйдёт в ответ

@app.post("/users/", response_model=UserResponse)
async def create_user(user: UserCreate):
    # Автоматическая фильтрация: только поля из UserResponse
    return created_user
```

### Nested models:
```python
class Address(BaseModel):
    city: str
    zip_code: str

class User(BaseModel):
    name: str
    address: Address  # Вложенная модель
    tags: list[str]   # Список строк
```

### Валидация Query/Path параметров:
```python
from fastapi import Query, Path

@app.get("/items/{item_id}")
async def read_items(
    item_id: int = Path(..., title="Item ID", ge=1),
    q: str = Query(None, max_length=50)
):
    ...
```

(Building Python Web APIs with FastAPI, глава 2-3)
