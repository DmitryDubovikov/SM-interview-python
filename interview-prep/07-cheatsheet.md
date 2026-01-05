# Python Interview Cheatsheet

## Concurrency — главная таблица выбора

### Когда что использовать

| Сценарий | Инструмент | Почему именно он |
|----------|------------|------------------|
| Много HTTP запросов (100+) | `asyncio` + `aiohttp` | Минимальный overhead, один поток обслуживает тысячи соединений |
| Web сервер с высокой нагрузкой | `asyncio` (FastAPI, aiohttp) | Эффективная обработка I/O-bound запросов |
| Параллельное чтение файлов | `threading` или `asyncio` | I/O-bound, GIL отпускается при I/O |
| CPU-intensive вычисления | `multiprocessing` | Единственный способ обойти GIL и использовать все ядра |
| Простая параллельность (3-5 задач) | `concurrent.futures` | Унифицированный API, легко переключиться между threads/processes |
| Фоновые задачи в async приложении | `asyncio.create_task()` | Неблокирующий, не нужен overhead отдельного потока |
| Legacy синхронная библиотека в async коде | `asyncio.to_thread()` | Выносит блокирующий код в thread pool |
| Обработка очереди сообщений | Producer-Consumer + `asyncio.Queue` | Развязывает producer и consumer, контролируемая нагрузка |

### Сравнение подходов

| Критерий | `threading` | `multiprocessing` | `asyncio` |
|----------|-------------|-------------------|-----------|
| Память на задачу | ~8KB (стек) | ~25MB (процесс) | ~1KB (корутина) |
| Переключение | OS scheduler | OS scheduler | `await` (явное) |
| GIL | Мешает для CPU | Не мешает (разные процессы) | Нет проблемы (один поток) |
| Shared state | Легко, но опасно | Сложно (pickle, Queue) | Легко (один поток) |
| Отладка | Сложно (race conditions) | Проще | Проще (предсказуемо) |
| Масштабируемость | ~1000 потоков | ~CPU cores | ~100K+ корутин |

---

## Concurrency — частые вопросы на интервью

### GIL (Global Interpreter Lock)

**Q: Что такое GIL и зачем он нужен?**

GIL — это мьютекс в CPython, который позволяет только одному потоку выполнять Python bytecode одновременно. Нужен для защиты reference counting — механизма подсчёта ссылок, который определяет когда освобождать память.

Без GIL при одновременном изменении счётчика из разных потоков можно получить: утечку памяти (счётчик не дошёл до 0) или use-after-free (объект удалён раньше времени).

**Q: Когда GIL мешает, когда нет?**

| GIL мешает | GIL не мешает |
|------------|---------------|
| CPU-bound в threading | I/O операции (сеть, файлы, DB) |
| Числовые вычисления на чистом Python | C extensions с `Py_BEGIN_ALLOW_THREADS` |
| Парсинг, обработка данных | NumPy, pandas (внутри C, GIL отпущен) |

**Q: Как обойти GIL?**

1. `multiprocessing` — каждый процесс имеет свой GIL
2. C extensions с явным освобождением GIL
3. Free-threaded Python 3.13+ (экспериментально)
4. Альтернативные интерпретаторы (PyPy, но не для всего)

**Q: Что такое Free-threaded Python (PEP 703)?**

Экспериментальный режим в Python 3.13, где GIL отключён. Позволяет threads реально выполняться параллельно. Но: не все библиотеки совместимы, возможно падение производительности однопоточного кода.

```python
import sys
sys._is_gil_enabled()  # False в free-threaded build
```

---

### Threading — подводные камни

**Q: Почему `counter += 1` не потокобезопасно?**

Это три операции: LOAD (прочитать), ADD (добавить), STORE (записать). Между ними может произойти переключение потоков, и результат будет неверным.

```python
# ПЛОХО: race condition
counter = 0
def increment():
    global counter
    counter += 1  # НЕ атомарно!

# ХОРОШО: используем Lock
lock = threading.Lock()
def safe_increment():
    global counter
    with lock:
        counter += 1
```

**Q: Что такое deadlock и как его избежать?**

Deadlock — когда два потока ждут друг друга бесконечно. Поток A держит Lock1 и ждёт Lock2, поток B держит Lock2 и ждёт Lock1.

**Как избежать:**
- Всегда захватывать локи в одном порядке
- Использовать `lock.acquire(timeout=N)` вместо бесконечного ожидания
- Использовать `RLock` если нужна рекурсивная блокировка

**Q: Lock vs RLock vs Semaphore vs Event?**

| Примитив | Назначение | Пример использования |
|----------|------------|----------------------|
| `Lock` | Взаимное исключение | Защита shared state |
| `RLock` | Рекурсивный lock | Когда функция может вызвать себя |
| `Semaphore(N)` | Ограничение N одновременных доступов | Rate limiting, пул соединений |
| `Event` | Сигнализация между потоками | "Начинай работу", "Остановись" |
| `Condition` | Ожидание с условием | Producer-Consumer |

---

### asyncio — частые ошибки

**Q: Что произойдёт если забыть await?**

Корутина не выполнится. Python выдаст `RuntimeWarning: coroutine was never awaited`, но код не упадёт — просто ничего не произойдёт.

```python
# ПЛОХО
async def main():
    fetch_data("url")  # объект корутины создан и выброшен

# ХОРОШО
async def main():
    await fetch_data("url")
```

**Q: Почему нельзя использовать time.sleep() в async функции?**

`time.sleep()` блокирует весь event loop. Пока поток спит, никакие другие корутины не могут выполняться — весь asyncio "замирает".

```python
# ПЛОХО: блокирует event loop
async def bad():
    time.sleep(5)  # ВСЕ корутины остановлены на 5 сек

# ХОРОШО: не блокирует
async def good():
    await asyncio.sleep(5)  # event loop работает, другие задачи выполняются
```

**Q: gather vs TaskGroup — когда что?**

| `asyncio.gather()` | `asyncio.TaskGroup()` (3.11+) |
|--------------------|-------------------------------|
| При ошибке одной — остальные продолжают | При ошибке одной — ВСЕ отменяются |
| `return_exceptions=True` для продолжения | Все ошибки в ExceptionGroup |
| Можно забыть await на результате | Нельзя забыть — await при выходе из `async with` |
| Для независимых задач | Для зависимых/связанных задач |

**Q: Как правильно отменить задачу?**

```python
async def cancellable_work():
    try:
        while True:
            await asyncio.sleep(1)
    except asyncio.CancelledError:
        # cleanup
        raise  # ВАЖНО: пробросить дальше!

task = asyncio.create_task(cancellable_work())
task.cancel()
try:
    await task
except asyncio.CancelledError:
    pass  # ожидаемо
```

---

## Память и производительность — главные темы

### Как Python управляет памятью

**Reference Counting:**
- Каждый объект имеет счётчик ссылок
- При `=` счётчик увеличивается, при выходе из scope — уменьшается
- Когда счётчик = 0, память освобождается немедленно
- Проблема: не справляется с циклическими ссылками

**Generational GC:**
- Дополняет reference counting для циклических ссылок
- 3 поколения: 0 (молодые), 1 (средние), 2 (старые)
- Молодые объекты проверяются чаще (большинство объектов живут недолго)
- Запускается автоматически по порогам или вручную через `gc.collect()`

```python
import gc

gc.get_threshold()      # (700, 10, 10) — пороги поколений
gc.collect()            # принудительный запуск
gc.get_referrers(obj)   # кто ссылается на объект (для отладки)
gc.disable()            # отключить (осторожно! утечки)
```

---

### __slots__ — экономия памяти

**Q: Что делает `__slots__` и когда использовать?**

`__slots__` заменяет `__dict__` (словарь атрибутов) на фиксированный массив. Экономия памяти ~40-50% на экземпляр.

```python
class WithDict:
    def __init__(self, x, y):
        self.x = x
        self.y = y
# Каждый экземпляр: __dict__ (~100 bytes) + атрибуты

class WithSlots:
    __slots__ = ('x', 'y')
    def __init__(self, x, y):
        self.x = x
        self.y = y
# Каждый экземпляр: только атрибуты (~56 bytes)
```

**Когда использовать:**
- Создаёшь миллионы объектов одного типа
- Атрибуты известны заранее и не меняются
- Data classes, DTO, value objects

**Ограничения:**
- Нельзя добавлять новые атрибуты динамически
- Проблемы с множественным наследованием
- Нельзя использовать `__weakref__` без добавления в slots

---

### Профилирование — инструменты

| Инструмент | Что измеряет | Когда использовать |
|------------|--------------|-------------------|
| `cProfile` | CPU time по функциям | Найти медленные функции |
| `line_profiler` | CPU time по строкам | Детальный анализ "горячих" функций |
| `tracemalloc` | Аллокации памяти | Найти где выделяется память |
| `memory_profiler` | Память по строкам | Детальный анализ потребления |
| `pympler` | Размеры объектов | Анализ структуры данных |
| `timeit` | Микробенчмарки | Сравнение подходов |

**tracemalloc — поиск утечек памяти:**

```python
import tracemalloc

tracemalloc.start()

# ... код который анализируем ...

snapshot = tracemalloc.take_snapshot()
top_stats = snapshot.statistics('lineno')

print("Top 10 по памяти:")
for stat in top_stats[:10]:
    print(stat)
```

**cProfile — профилирование CPU:**

```bash
# Командная строка
python -m cProfile -s cumtime script.py

# В коде
import cProfile
cProfile.run('my_function()', sort='cumtime')
```

---

### Утечки памяти — как искать

**Типичные причины утечек:**

1. **Циклические ссылки с `__del__`** — GC не может их собрать
2. **Глобальные кэши без ограничений** — растут бесконечно
3. **Closure захватывает большие объекты** — они не освобождаются
4. **Callback'и и listeners** — регистрируются, но не отписываются

**Алгоритм поиска:**

```python
import gc
import tracemalloc

# 1. Включить tracemalloc
tracemalloc.start()

# 2. Сделать snapshot ДО
snapshot1 = tracemalloc.take_snapshot()

# 3. Выполнить подозрительный код
do_work()

# 4. Принудительно собрать мусор
gc.collect()

# 5. Сделать snapshot ПОСЛЕ
snapshot2 = tracemalloc.take_snapshot()

# 6. Сравнить
diff = snapshot2.compare_to(snapshot1, 'lineno')
for stat in diff[:10]:
    print(stat)  # покажет где выросла память
```

---

### Оптимизация — что делать

**String interning:**
```python
# Python автоматически интернирует короткие строки
a = "hello"
b = "hello"
a is b  # True — один объект в памяти

# Принудительное интернирование
import sys
s = sys.intern("my_string")
```

**Кэширование с lru_cache:**
```python
from functools import lru_cache, cache

@lru_cache(maxsize=128)  # LRU с ограничением
def expensive(n):
    return heavy_computation(n)

@cache  # без ограничения (осторожно с памятью!)
def pure_func(x):
    return x * 2

# Статистика
expensive.cache_info()  # hits, misses, size
expensive.cache_clear()  # очистить кэш
```

**Generator вместо list:**
```python
# ПЛОХО: создаёт список в памяти
sum([x**2 for x in range(1_000_000)])  # ~8MB

# ХОРОШО: генератор, O(1) память
sum(x**2 for x in range(1_000_000))  # ~0MB
```

---

## Структуры данных — сложность операций

### list

| Операция | Сложность | Примечание |
|----------|-----------|------------|
| `list[i]` | O(1) | Прямой доступ по индексу |
| `append(x)` | O(1)* | Amortized, иногда O(n) при расширении |
| `pop()` | O(1) | С конца |
| `pop(0)` | O(n) | С начала — используй `deque`! |
| `insert(i, x)` | O(n) | Сдвигает элементы |
| `x in list` | O(n) | Линейный поиск |
| `sort()` | O(n log n) | Timsort |

### dict / set

| Операция | Сложность | Примечание |
|----------|-----------|------------|
| `d[key]` | O(1)* | Worst case O(n) при коллизиях |
| `d[key] = val` | O(1)* | Amortized |
| `key in d` | O(1)* | Хэш-таблица |
| `del d[key]` | O(1)* | |
| `len(d)` | O(1) | Хранится отдельно |

*Hash collision может дать O(n), но на практике редко.

### collections.deque

| Операция | Сложность | Примечание |
|----------|-----------|------------|
| `append(x)` | O(1) | Справа |
| `appendleft(x)` | O(1) | Слева |
| `pop()` | O(1) | Справа |
| `popleft()` | O(1) | Слева |
| `d[i]` | O(n) | Для random access используй list |

---

## Quick Reference — синтаксис

### asyncio (Python 3.11+)

```python
import asyncio

# Запуск async программы
asyncio.run(main())

# Параллельные задачи
results = await asyncio.gather(coro1(), coro2(), coro3())

# TaskGroup — структурированный concurrency
async with asyncio.TaskGroup() as tg:
    task1 = tg.create_task(fetch("url1"))
    task2 = tg.create_task(fetch("url2"))
# здесь все задачи завершены

# Таймаут
async with asyncio.timeout(5.0):
    await slow_operation()

# Синхронный код в async
result = await asyncio.to_thread(blocking_func, arg)

# Семафор для rate limiting
sem = asyncio.Semaphore(10)
async with sem:
    await fetch(url)
```

### concurrent.futures

```python
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor

# Threading (I/O-bound)
with ThreadPoolExecutor(max_workers=10) as executor:
    results = list(executor.map(fetch, urls))

# Multiprocessing (CPU-bound)
with ProcessPoolExecutor(max_workers=4) as executor:
    results = list(executor.map(compute, data))

# Отдельные задачи с callback
future = executor.submit(func, arg)
future.add_done_callback(on_complete)
result = future.result(timeout=10)
```

### threading примитивы

```python
import threading

# Lock
lock = threading.Lock()
with lock:
    shared_resource += 1

# RLock (рекурсивный)
rlock = threading.RLock()
with rlock:
    with rlock:  # можно вложенно
        pass

# Semaphore
sem = threading.Semaphore(5)
with sem:
    use_limited_resource()

# Event
event = threading.Event()
event.set()      # сигнал "готово"
event.clear()    # сброс
event.wait()     # ждать сигнала
```

---

## Антипаттерны — что НЕ делать

```python
# 1. Блокирующий код в async
async def bad():
    time.sleep(5)  # ВЕСЬ event loop заблокирован
    requests.get(url)  # тоже блокирует!

async def good():
    await asyncio.sleep(5)
    async with aiohttp.ClientSession() as s:
        await s.get(url)

# 2. Race condition
counter = 0
def bad_increment():
    global counter
    counter += 1  # НЕ атомарно

lock = threading.Lock()
def good_increment():
    global counter
    with lock:
        counter += 1

# 3. Lambda в multiprocessing
pool.map(lambda x: x*2, items)  # pickle error!

def double(x): return x * 2
pool.map(double, items)  # OK

# 4. Fire-and-forget без await
async def bad():
    asyncio.create_task(work())  # может не завершиться
    return

async def good():
    task = asyncio.create_task(work())
    # ... другая работа ...
    await task  # дожидаемся

# 5. Catch-all в async
async def bad():
    try:
        await work()
    except Exception:  # ловит CancelledError!
        pass

async def good():
    try:
        await work()
    except asyncio.CancelledError:
        raise  # ВСЕГДА пробрасывай
    except Exception:
        handle_error()
```

---

## HTTP коды — самые важные

```
2xx — Успех
200 OK              — стандартный успех
201 Created         — создано (POST)
204 No Content      — успех без тела (DELETE)

4xx — Ошибки клиента
400 Bad Request     — невалидный запрос
401 Unauthorized    — не аутентифицирован (нет токена)
403 Forbidden       — нет прав (токен есть, но доступ запрещён)
404 Not Found       — ресурс не найден
409 Conflict        — конфликт (duplicate, version mismatch)
422 Unprocessable   — ошибка валидации (JSON валиден, но данные нет)
429 Too Many Req    — rate limit превышен

5xx — Ошибки сервера
500 Internal Error  — необработанная ошибка
502 Bad Gateway     — upstream сервер не отвечает
503 Unavailable     — сервис временно недоступен
504 Gateway Timeout — upstream timeout
```
