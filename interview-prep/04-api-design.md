# API Design

API (Application Programming Interface) — это контракт между сервером и клиентом. Хороший API понятен, предсказуем и удобен в использовании. В этом разделе рассмотрим REST — самый распространённый стиль проектирования веб-API.

## REST API

### Что такое REST

REST (Representational State Transfer) — это архитектурный стиль, а не строгий стандарт. Главная идея: работаем с **ресурсами** (пользователи, заказы, товары), а HTTP-методы определяют **действия** над ними.

### Принципы REST

1. **Client-Server** — клиент и сервер независимы. Клиент не знает, как хранятся данные, сервер не знает, как они отображаются.

2. **Stateless** — каждый запрос содержит всё необходимое. Сервер не помнит предыдущие запросы клиента.

3. **Cacheable** — ответы можно кэшировать, если сервер разрешает (через заголовки).

4. **Uniform Interface** — одинаковый способ работы с разными ресурсами. GET всегда читает, DELETE всегда удаляет.

5. **Layered System** — между клиентом и сервером могут быть прокси, балансировщики, кэши — клиент об этом не знает.

### HTTP методы и идемпотентность

**Идемпотентность** — ключевое понятие. Операция идемпотентна, если повторный вызов даёт тот же результат. Это важно для надёжности: если запрос не дошёл, можно безопасно повторить.

| Метод | CRUD | Идемпотентный | Safe | Тело запроса |
|-------|------|---------------|------|--------------|
| GET | Read | Да | Да | Нет |
| POST | Create | Нет | Нет | Да |
| PUT | Update/Replace | Да | Нет | Да |
| PATCH | Update/Partial | Нет* | Нет | Да |
| DELETE | Delete | Да | Нет | Нет |

- **Safe** — не изменяет данные (можно вызывать сколько угодно без последствий)
- **Идемпотентный** — повторный вызов даёт тот же результат

Примеры идемпотентности:

```
GET /users/123      — всегда возвращает того же пользователя (идемпотентен)
PUT /users/123      — всегда заменяет на те же данные (идемпотентен)
DELETE /users/123   — первый раз удаляет, потом 404, но состояние системы то же (идемпотентен)
POST /users         — каждый раз создаёт НОВОГО пользователя (НЕ идемпотентен!)
```

*PATCH может быть идемпотентным ("установить status=active") или нет ("увеличить counter на 1").

### Коды ответов

Коды говорят клиенту, что произошло. Правильный код — часть хорошего API.

```
2xx — Успех
  200 OK              — общий успех (GET, PUT, PATCH)
  201 Created         — создан ресурс (POST) — обычно возвращает созданный объект
  204 No Content      — успех без тела ответа (DELETE)

3xx — Перенаправление
  301 Moved Permanently — ресурс переехал навсегда
  304 Not Modified    — для кэширования (данные не изменились)

4xx — Ошибка клиента (клиент сделал что-то не так)
  400 Bad Request     — невалидный JSON, неправильный формат
  401 Unauthorized    — не аутентифицирован (нет токена или токен невалиден)
  403 Forbidden       — аутентифицирован, но нет прав на это действие
  404 Not Found       — ресурс не найден
  409 Conflict        — конфликт (например, email уже занят)
  422 Unprocessable   — данные валидны по формату, но не проходят бизнес-валидацию
  429 Too Many Requests — превышен rate limit

5xx — Ошибка сервера (сервер сломался)
  500 Internal Error  — общая ошибка сервера
  502 Bad Gateway     — сервер-прокси не смог достучаться до backend
  503 Service Unavailable — сервис временно недоступен (перегрузка, maintenance)
```

**Частая путаница 401 vs 403:**
- **401** — "Кто ты? Покажи документы" (нет аутентификации)
- **403** — "Я тебя знаю, но сюда тебе нельзя" (нет авторизации)

### Дизайн URL

URL в REST описывают ресурсы, а не действия. Используй существительные во множественном числе:

```
# ХОРОШО — существительные, описывают ресурсы
GET    /users              — получить список пользователей
GET    /users/123          — получить пользователя с id=123
POST   /users              — создать пользователя
PUT    /users/123          — заменить пользователя целиком
PATCH  /users/123          — обновить часть данных пользователя
DELETE /users/123          — удалить пользователя

# ПЛОХО — глаголы в URL
GET    /getUsers           ❌
POST   /createUser         ❌
POST   /deleteUser/123     ❌
```

**Вложенные ресурсы** — когда один ресурс принадлежит другому:

```
GET    /users/123/posts    — все посты пользователя 123
POST   /users/123/posts    — создать пост для пользователя 123
GET    /users/123/posts/456 — конкретный пост конкретного пользователя
```

**Query parameters** — для фильтрации, сортировки, пагинации:

```
GET /users?status=active&sort=name&page=2&limit=20
```

**Действия, которые не укладываются в CRUD** — используй вложенные ресурсы или POST:

```
POST /users/123/activate    — активировать пользователя
POST /orders/456/cancel     — отменить заказ
POST /emails/send           — отправить email (не создаём ресурс, а выполняем действие)
```

### Версионирование API

API развивается, но нельзя ломать старых клиентов. Решение — версии:

```
# В URL (самый популярный способ — явно, просто)
/api/v1/users
/api/v2/users

# В заголовке (чище URL, но сложнее тестировать)
Accept: application/vnd.myapi.v2+json

# Query parameter (редко используется)
/api/users?version=2
```

---

## Stateful vs Stateless

### Stateless API

В stateless API сервер **не помнит** клиента между запросами. Каждый запрос — как первый: клиент должен передать всю информацию (кто он, что хочет).

```python
# Каждый запрос содержит токен — сервер не хранит сессию
headers = {
    "Authorization": "Bearer eyJhbGc..."  # JWT токен с информацией о пользователе
}
response = requests.get("/api/users/me", headers=headers)
```

**Почему это хорошо:**
- **Масштабирование** — любой сервер из кластера может обработать любой запрос
- **Надёжность** — если сервер упал, состояние не потеряно (его и не было)
- **Простота** — проще отлаживать, нет скрытого состояния

**Недостатки:**
- Больше данных в каждом запросе (токен может быть большим)
- Сложнее реализовать пошаговые процессы (wizards)

### Stateful API

В stateful API сервер **помнит** клиента через сессии. Клиент получает session ID, а данные хранятся на сервере.

```python
# Сервер запоминает сессию, клиент хранит только ID в cookie
session = requests.Session()
session.post("/login", data={"user": "admin", "pass": "secret"})
# Cookie с session_id автоматически сохранён

response = session.get("/api/users/me")  # Сервер находит сессию по cookie
```

**Почему это может быть лучше:**
- Меньше данных в запросах (только маленький session ID)
- Проще для некоторых сценариев (корзина покупок, wizard)

**Недостатки:**
- **Масштабирование сложнее** — нужны sticky sessions или общее хранилище (Redis)
- **Надёжность ниже** — если сервер упал, сессии потеряны
- **Состояние может рассинхронизироваться** между серверами

### JWT vs Sessions — сравнение

JWT (JSON Web Token) и Sessions — два способа аутентификации:

| Аспект | JWT | Sessions |
|--------|-----|----------|
| Где хранятся данные | В самом токене (на клиенте) | На сервере (Redis, DB) |
| Масштабирование | Отлично (серверы независимы) | Нужно shared storage |
| Отзыв доступа | Сложно (нужен blacklist) | Легко (удалить сессию) |
| Размер | Больше (~1KB) | Маленький ID (~32 байта) |
| Stateless | Да | Нет |

**JWT** — токен содержит зашифрованные данные:

```python
# JWT состоит из трёх частей: header.payload.signature
token = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoxMjMsImV4cCI6MTY5OTk5OTk5OX0.abc123"

# payload (можно декодировать без секрета):
# {"user_id": 123, "exp": 1699999999}
```

**Session** — только ID, данные на сервере:

```python
session_id = "abc123xyz"
# Данные в Redis: redis.get("session:abc123xyz") → {"user_id": 123, "cart": [...]}
```

### Когда что выбрать

```
Stateless (JWT) — выбирай когда:
  ✅ Микросервисы (сервисы не должны делить состояние)
  ✅ Мобильные приложения (нет cookies)
  ✅ API для третьих сторон
  ✅ Высокая нагрузка (проще масштабировать)

Stateful (Sessions) — выбирай когда:
  ✅ Монолитное веб-приложение
  ✅ Нужен быстрый отзыв доступа (заблокировал — сразу не работает)
  ✅ Чувствительные данные (не хочешь хранить на клиенте)
  ✅ Сложные сценарии (многошаговые формы, корзина)
```

---

## Реализация с FastAPI

FastAPI — современный Python-фреймворк для API. Быстрый, с автоматической документацией и валидацией.

### Базовая структура

Pydantic модели определяют формат данных и автоматически валидируют запросы:

```python
from fastapi import FastAPI, HTTPException, Depends, status
from pydantic import BaseModel

app = FastAPI()

# Pydantic модели — описывают структуру данных
class UserCreate(BaseModel):
    name: str
    email: str

class UserResponse(BaseModel):
    id: int
    name: str
    email: str

    class Config:
        from_attributes = True  # Позволяет создавать из ORM-объектов

# Эндпоинты — CRUD операции
@app.get("/users", response_model=list[UserResponse])
async def list_users():
    """Получить список всех пользователей"""
    return await db.get_users()

@app.get("/users/{user_id}", response_model=UserResponse)
async def get_user(user_id: int):
    """Получить пользователя по ID"""
    user = await db.get_user(user_id)
    if not user:
        raise HTTPException(status_code=404, detail="User not found")
    return user

@app.post("/users", response_model=UserResponse, status_code=status.HTTP_201_CREATED)
async def create_user(user: UserCreate):
    """Создать нового пользователя"""
    return await db.create_user(user)

@app.delete("/users/{user_id}", status_code=status.HTTP_204_NO_CONTENT)
async def delete_user(user_id: int):
    """Удалить пользователя"""
    deleted = await db.delete_user(user_id)
    if not deleted:
        raise HTTPException(status_code=404, detail="User not found")
```

### Dependency Injection — переиспользуемая логика

Зависимости (dependencies) позволяют вынести общую логику (аутентификация, права доступа) и переиспользовать:

```python
from fastapi import Depends, Header, HTTPException

# Зависимость для аутентификации — проверяет токен
async def get_current_user(authorization: str = Header(...)):
    """Извлекает пользователя из JWT токена"""
    token = authorization.replace("Bearer ", "")
    user = await verify_token(token)
    if not user:
        raise HTTPException(status_code=401, detail="Invalid token")
    return user

# Зависимость для проверки прав — использует другую зависимость
def require_admin(user = Depends(get_current_user)):
    """Проверяет, что пользователь — админ"""
    if not user.is_admin:
        raise HTTPException(status_code=403, detail="Admin required")
    return user

# Использование — admin уже проверен, если дошли сюда
@app.delete("/users/{user_id}")
async def delete_user(user_id: int, admin = Depends(require_admin)):
    await db.delete_user(user_id)
```

### Middleware — обработка всех запросов

Middleware выполняется для каждого запроса — логирование, метрики, CORS:

```python
from fastapi import Request
from fastapi.middleware.cors import CORSMiddleware
import time

# CORS — разрешаем запросы с других доменов
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://example.com"],  # Откуда можно
    allow_methods=["*"],                     # Какие методы
    allow_headers=["*"],                     # Какие заголовки
)

# Кастомный middleware — добавляем время обработки в заголовок
@app.middleware("http")
async def add_timing_header(request: Request, call_next):
    start = time.time()
    response = await call_next(request)  # Вызываем следующий обработчик
    duration = time.time() - start
    response.headers["X-Process-Time"] = str(duration)
    return response
```

### Обработка ошибок

Кастомные исключения позволяют возвращать структурированные ошибки:

```python
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse

app = FastAPI()

class AppException(Exception):
    """Базовое исключение приложения"""
    def __init__(self, code: str, message: str, status_code: int = 400):
        self.code = code
        self.message = message
        self.status_code = status_code

@app.exception_handler(AppException)
async def app_exception_handler(request: Request, exc: AppException):
    """Обработчик — преобразует исключение в JSON-ответ"""
    return JSONResponse(
        status_code=exc.status_code,
        content={
            "error": {
                "code": exc.code,
                "message": exc.message
            }
        }
    )

# Использование
@app.get("/users/{user_id}")
async def get_user(user_id: int):
    user = await db.get_user(user_id)
    if not user:
        raise AppException(
            code="USER_NOT_FOUND",
            message=f"User {user_id} not found",
            status_code=404
        )
    return user
```

---

## Best Practices

### Формат ответа — единообразие

Договорись о формате и используй везде одинаково:

```json
// Успешный ответ
{
  "data": { "id": 1, "name": "John" },
  "meta": { "total": 100, "page": 1 }
}

// Ошибка
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid email format",
    "details": [
      { "field": "email", "message": "Must be valid email" }
    ]
  }
}
```

### Пагинация

Для списков всегда используй пагинацию — никогда не возвращай все записи:

```python
@app.get("/users")
async def list_users(
    page: int = 1,
    limit: int = 20,
    sort: str = "created_at",
    order: str = "desc"
):
    offset = (page - 1) * limit
    users = await db.get_users(offset=offset, limit=limit, sort=sort, order=order)
    total = await db.count_users()

    return {
        "data": users,
        "meta": {
            "total": total,
            "page": page,
            "limit": limit,
            "pages": (total + limit - 1) // limit  # Округление вверх
        }
    }
```

### Rate Limiting — защита от злоупотреблений

Ограничивай количество запросов от одного клиента:

```python
from slowapi import Limiter
from slowapi.util import get_remote_address

limiter = Limiter(key_func=get_remote_address)
app.state.limiter = limiter

@app.get("/api/resource")
@limiter.limit("100/minute")  # Максимум 100 запросов в минуту с одного IP
async def get_resource(request: Request):
    return {"data": "resource"}
```

---

## Частые вопросы на интервью

1. **Что такое REST?**
   - Архитектурный стиль для API. Ключевые принципы: stateless (без состояния), uniform interface (единообразный интерфейс), работа с ресурсами через HTTP-методы.

2. **Разница PUT и PATCH?**
   - PUT заменяет ресурс целиком (нужно передать все поля)
   - PATCH обновляет только переданные поля

3. **Что такое идемпотентность?**
   - Повторный вызов операции даёт тот же результат. GET, PUT, DELETE — идемпотентны. POST — нет.

4. **Когда 401, когда 403?**
   - 401 Unauthorized — клиент не аутентифицирован (нет токена, токен невалиден)
   - 403 Forbidden — клиент аутентифицирован, но нет прав на это действие

5. **JWT vs Sessions?**
   - JWT: stateless, данные в токене на клиенте, сложно отозвать, отлично масштабируется
   - Sessions: stateful, данные на сервере, легко отозвать, нужно shared storage для масштабирования
