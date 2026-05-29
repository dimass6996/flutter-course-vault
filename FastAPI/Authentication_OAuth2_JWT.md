---
tags: [fastapi, python, security, auth]
source_book: "Building Python Web APIs with FastAPI (Adeshina)"
difficulty: "эксперт"
---

# Аутентификация в FastAPI (OAuth2 + JWT)

## Как защитить API

### Схема:
```
Client → POST /token (username + password)
       ← Access Token (JWT)
       
Client → GET /protected (Authorization: Bearer <token>)
       ← Protected data
```

### OAuth2 Password Flow:
```python
from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

@app.post("/token")
async def login(form_data: OAuth2PasswordRequestForm = Depends()):
    user = authenticate_user(form_data.username, form_data.password)
    if not user:
        raise HTTPException(status_code=401)
    access_token = create_access_token(data={"sub": user.username})
    return {"access_token": access_token, "token_type": "bearer"}

@app.get("/users/me")
async def read_users_me(token: str = Depends(oauth2_scheme)):
    # Проверяем JWT токен
    payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
    return get_user(payload["sub"])
```

### JWT (JSON Web Token):
```
Header.Payload.Signature
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1c2VyMSJ9.подпись

Header: алгоритм (HS256)
Payload: данные (user_id, exp)
Signature: HMAC-SHA256(header + payload, secret)
```

### Хеширование паролей:
```python
from passlib.context import CryptContext
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

hashed = pwd_context.hash("password123")  # bcrypt хеш
pwd_context.verify("password123", hashed)  # True
```

### CORS (Cross-Origin Resource Sharing):
```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],  # Flutter web
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

(Building Python Web APIs with FastAPI, глава 7)
