# Concurrency и Parallelism в Python

Многозадачность в Python — одна из самых частых тем на интервью. Важно понимать разницу между подходами и когда какой использовать.

## Ключевые понятия

### Concurrency vs Parallelism — в чём разница?

Это разные вещи, хотя часто путают:

**Concurrency (конкурентность)** — это способность программы **управлять** несколькими задачами одновременно. Задачи могут выполняться не параллельно, а по очереди, быстро переключаясь.

**Parallelism (параллелизм)** — это **физическое** одновременное выполнение задач на разных CPU-ядрах.

| Аспект | Concurrency | Parallelism |
|--------|-------------|-------------|
| Суть | Управление множеством задач | Физическое одновременное выполнение |
| Метафора | Один повар готовит 3 блюда, переключаясь между ними | 3 повара готовят 3 блюда одновременно |
| Требования | Достаточно 1 CPU core | Нужно несколько CPU cores |
| В Python | asyncio, threading | multiprocessing |

**Ключевая мысль для интервью:** Concurrency — про структуру программы (как организован код), Parallelism — про выполнение (как работает железо). Можно иметь concurrency без parallelism — например, asyncio на одном ядре.

### I/O-bound vs CPU-bound — какая у тебя задача?

Прежде чем выбирать инструмент, определи тип задачи:

**I/O-bound** — программа ждёт внешние ресурсы:
- Сетевые запросы (HTTP, WebSocket)
- Чтение/запись файлов
- Запросы к базе данных
- Ввод пользователя

Здесь CPU простаивает, пока ждём ответа. Решение: **asyncio** или **threading** — пока один запрос ждёт, обрабатываем другой.

**CPU-bound** — программа активно считает:
- Обработка данных
- Машинное обучение
- Криптография
- Сжатие/распаковка

Здесь CPU загружен на 100%. Решение: **multiprocessing** — раскидываем работу по нескольким ядрам, обходим GIL.

### Когда что использовать — шпаргалка

| Задача | Инструмент | Почему |
|--------|------------|--------|
| 1000 HTTP запросов | asyncio | Минимальный overhead, отлично масштабируется |
| Чтение 10 файлов параллельно | threading / asyncio | I/O-bound, GIL не мешает |
| Обработка 1М записей | multiprocessing | CPU-bound, нужен обход GIL |
| Простой параллелизм | concurrent.futures | Унифицированный API для threads и processes |

---

## Threading — многопоточность

Потоки (threads) — это "лёгкие" параллельные исполнители внутри одного процесса. Они делят общую память, что удобно, но опасно (race conditions).

### Создание потоков

Два способа создать поток:

```python
import threading

# Способ 1: передаём функцию (чаще всего используется)
def worker(name: str) -> None:
    print(f"Worker {name} started")

t = threading.Thread(target=worker, args=("A",))
t.start()   # Запускаем поток
t.join()    # Ждём завершения — ВАЖНО!

# Способ 2: наследование от Thread (редко нужно)
class MyThread(threading.Thread):
    def run(self):
        print("Running")

t = MyThread()
t.start()
```

### Daemon threads — фоновые потоки

Обычный поток держит программу живой, пока не завершится. Daemon-поток — нет: программа завершится, не дожидаясь его.

```python
t = threading.Thread(target=worker, daemon=True)
t.start()
# Программа может завершиться, не дожидаясь daemon-потока
```

**Осторожно:** daemon-потоки могут быть убиты посреди работы. Файлы могут не дозаписаться, ресурсы не освободиться. Используй только для задач, которые можно безопасно прервать.

### Примитивы синхронизации

Когда потоки работают с общими данными, нужна синхронизация. Иначе — race conditions.

#### Lock — базовая блокировка

Lock — это замок: только один поток может его захватить. Остальные ждут.

```python
lock = threading.Lock()
counter = 0

def safe_increment():
    global counter
    with lock:  # Захватываем lock, автоматически освободим при выходе
        counter += 1

# То же самое без with (более явно, но легко забыть release):
def safe_increment_manual():
    global counter
    lock.acquire()  # Захватываем
    try:
        counter += 1
    finally:
        lock.release()  # ОБЯЗАТЕЛЬНО освобождаем, даже при ошибке
```

**Почему `counter += 1` — не атомарная операция?**
В байткоде это: загрузить counter → прибавить 1 → сохранить. Между этими шагами может вклиниться другой поток.

#### RLock — реентерабельный Lock

Обычный Lock нельзя захватить дважды из одного потока — будет deadlock. RLock можно:

```python
rlock = threading.RLock()

def outer():
    with rlock:
        inner()  # Тоже пытается захватить rlock — с Lock был бы deadlock!

def inner():
    with rlock:
        print("Inside inner")
```

**Когда нужен:** рекурсивные функции или методы класса, которые вызывают друг друга.

#### Semaphore — ограничение количества

Semaphore — это Lock с счётчиком. Позволяет N потокам одновременно работать с ресурсом:

```python
# Максимум 5 одновременных соединений к базе данных
sem = threading.Semaphore(5)

def query_database():
    with sem:  # Если уже 5 потоков внутри — ждём
        make_connection()
        # Делаем запрос
    # Освободили место для следующего
```

#### Event — сигнализация между потоками

Event — это флаг "да/нет". Потоки могут ждать его установки:

```python
event = threading.Event()

# Поток 1: ждёт сигнала
def waiter():
    print("Waiting for signal...")
    event.wait()  # Блокируется до set()
    print("Got signal!")

# Поток 2: подаёт сигнал
def signaler():
    time.sleep(2)
    print("Sending signal")
    event.set()    # Разблокирует всех ожидающих
    # event.clear()  # Можно сбросить для повторного использования
```

#### Condition — сложная синхронизация

Condition объединяет Lock и возможность ждать условия. Классика для producer-consumer:

```python
cond = threading.Condition()
queue = []

# Producer — создаёт данные
def producer():
    with cond:  # Захватываем lock
        queue.append(item)
        cond.notify()  # Будим одного consumer'а (notify_all — всех)

# Consumer — ждёт и обрабатывает данные
def consumer():
    with cond:
        while not queue:  # Проверяем условие в цикле!
            cond.wait()   # Освобождает lock, ждёт notify, снова захватывает lock
        item = queue.pop(0)
```

**Почему `while`, а не `if`?** Spurious wakeup — поток может проснуться без notify. Всегда проверяй условие в цикле.

### ThreadPoolExecutor — удобный пул потоков

Создавать поток на каждую задачу — дорого. Пул переиспользует потоки:

```python
from concurrent.futures import ThreadPoolExecutor, as_completed

def fetch_url(url: str) -> str:
    response = requests.get(url)
    return response.text

urls = ["http://example1.com", "http://example2.com", "http://example3.com"]

# Способ 1: map — результаты В ТОМ ЖЕ порядке, что и входные данные
with ThreadPoolExecutor(max_workers=5) as executor:
    results = list(executor.map(fetch_url, urls))
    # results[0] — ответ от example1.com, даже если он пришёл последним

# Способ 2: submit + as_completed — результаты ПО МЕРЕ готовности
with ThreadPoolExecutor(max_workers=5) as executor:
    futures = {executor.submit(fetch_url, url): url for url in urls}
    for future in as_completed(futures):  # Кто первый готов — того и обрабатываем
        url = futures[future]
        try:
            result = future.result()
            print(f"{url}: {len(result)} bytes")
        except Exception as e:
            print(f"{url} failed: {e}")
```

### GIL и threading — когда работает, когда нет

GIL (Global Interpreter Lock) — мьютекс, который позволяет только одному потоку выполнять Python-код. Но GIL **освобождается** при I/O операциях!

```python
# Это работает хорошо — I/O-bound, GIL освобождается при ожидании
def download(url):
    response = requests.get(url)  # Пока ждём ответ — GIL свободен
    return response.text
# 10 потоков скачают 10 URL почти параллельно

# Это НЕ даст ускорения — CPU-bound, GIL держится
def compute(n):
    return sum(i*i for i in range(n))  # GIL захвачен всё время вычислений
# 10 потоков НЕ быстрее одного! Они выполняются по очереди.
```

---

## Multiprocessing — многопроцессность

Процессы (processes) — это полностью независимые исполнители со своей памятью и своим GIL. Нет общей памяти — нет race conditions (но и передавать данные сложнее).

### Process vs Thread — ключевые различия

| Аспект | Thread | Process |
|--------|--------|---------|
| Память | Общая (удобно, но опасно) | Изолированная (безопасно, но нужен IPC) |
| GIL | Ограничивает CPU-bound | Не влияет (у каждого свой GIL) |
| Создание | Быстрое (~микросекунды) | Медленное (~миллисекунды) |
| Коммуникация | Через общую память | Через Queue, Pipe (с сериализацией) |
| Отладка | Сложнее (race conditions) | Проще (изоляция) |

### Создание процессов

```python
from multiprocessing import Process
import os

def worker(name: str) -> None:
    print(f"Worker {name}, PID: {os.getpid()}")

# ВАЖНО: на Windows код создания процессов должен быть защищён
if __name__ == "__main__":
    p = Process(target=worker, args=("A",))
    p.start()
    p.join()  # Ждём завершения
```

**Почему `if __name__ == "__main__"`?** На Windows процессы создаются через spawn — импортируется модуль заново. Без защиты код создания процесса выполнится рекурсивно.

### Pool — пул процессов

Как ThreadPoolExecutor, но для процессов:

```python
from multiprocessing import Pool

def square(x: int) -> int:
    return x * x

if __name__ == "__main__":
    with Pool(processes=4) as pool:
        # map — сохраняет порядок, ждёт все результаты
        results = pool.map(square, range(10))
        # [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]

        # imap — итератор, экономит память на больших данных
        for result in pool.imap(square, range(10)):
            print(result)

        # imap_unordered — по мере готовности (быстрее если порядок не важен)
        for result in pool.imap_unordered(square, range(10)):
            print(result)

        # starmap — для функций с несколькими аргументами
        args = [(1, 2), (3, 4), (5, 6)]
        results = pool.starmap(lambda a, b: a + b, args)  # [3, 7, 11]
```

### Queue — очередь между процессами

Queue — безопасный способ передавать данные между процессами:

```python
from multiprocessing import Process, Queue

def producer(q: Queue) -> None:
    for i in range(5):
        q.put(i)  # Кладём в очередь
    q.put(None)   # Сигнал "больше данных не будет"

def consumer(q: Queue) -> None:
    while True:
        item = q.get()  # Берём из очереди (блокируется, если пусто)
        if item is None:
            break
        print(f"Got: {item}")

if __name__ == "__main__":
    q = Queue()
    p1 = Process(target=producer, args=(q,))
    p2 = Process(target=consumer, args=(q,))
    p1.start()
    p2.start()
    p1.join()
    p2.join()
```

### Pipe — двусторонняя связь

Pipe — прямой канал между двумя процессами:

```python
from multiprocessing import Process, Pipe

def worker(conn):
    conn.send("Hello from worker")  # Отправляем
    msg = conn.recv()                # Получаем
    print(f"Worker received: {msg}")
    conn.close()

if __name__ == "__main__":
    parent_conn, child_conn = Pipe()  # Два конца трубы
    p = Process(target=worker, args=(child_conn,))
    p.start()
    print(parent_conn.recv())          # "Hello from worker"
    parent_conn.send("Hello from parent")
    p.join()
```

### shared_memory (Python 3.8+) — общая память без копирования

Для больших данных (например, numpy-массивов) Queue медленная — данные сериализуются. shared_memory позволяет процессам работать с одной областью памяти:

```python
from multiprocessing import shared_memory, Process
import numpy as np

def worker(shm_name: str, shape: tuple, dtype) -> None:
    # Подключаемся к существующей shared memory по имени
    existing_shm = shared_memory.SharedMemory(name=shm_name)
    arr = np.ndarray(shape, dtype=dtype, buffer=existing_shm.buf)
    arr[0] = 999  # Изменяем данные — основной процесс увидит изменения!
    existing_shm.close()

if __name__ == "__main__":
    # Создаём массив
    original = np.array([1, 2, 3, 4, 5])

    # Создаём shared memory и копируем данные
    shm = shared_memory.SharedMemory(create=True, size=original.nbytes)
    shared_arr = np.ndarray(original.shape, dtype=original.dtype, buffer=shm.buf)
    shared_arr[:] = original[:]

    # Запускаем процесс, который изменит данные
    p = Process(target=worker, args=(shm.name, original.shape, original.dtype))
    p.start()
    p.join()

    print(shared_arr)  # [999, 2, 3, 4, 5] — изменения видны!

    shm.close()
    shm.unlink()  # ВАЖНО: удаляем shared memory, иначе утечка
```

### ProcessPoolExecutor — унифицированный API

Такой же интерфейс, как ThreadPoolExecutor — легко переключаться:

```python
from concurrent.futures import ProcessPoolExecutor, as_completed

def heavy_computation(n: int) -> int:
    return sum(i * i for i in range(n))

if __name__ == "__main__":
    numbers = [10_000_000, 20_000_000, 30_000_000]

    with ProcessPoolExecutor(max_workers=3) as executor:
        futures = {executor.submit(heavy_computation, n): n for n in numbers}

        for future in as_completed(futures):
            n = futures[future]
            try:
                result = future.result()
                print(f"Sum for {n}: {result}")
            except Exception as e:
                print(f"Error for {n}: {e}")
```

---

## Частые ошибки и подводные камни

### 1. Race condition — гонка данных

Когда несколько потоков читают/пишут общие данные без синхронизации:

```python
# ПЛОХО: race condition
counter = 0
def increment():
    global counter
    counter += 1  # Это НЕ атомарно: read → add → write

# Запустим 1000 потоков, каждый вызовет increment()
# Ожидаем counter = 1000, но получим меньше!

# ХОРОШО: защищаем Lock'ом
lock = threading.Lock()
def safe_increment():
    global counter
    with lock:
        counter += 1
```

### 2. Deadlock — взаимная блокировка

Два потока ждут друг друга вечно:

```python
# ПЛОХО: deadlock возможен
lock1, lock2 = Lock(), Lock()

# Thread 1:            # Thread 2:
lock1.acquire()        lock2.acquire()
lock2.acquire()        lock1.acquire()  # Оба ждут друг друга!

# РЕШЕНИЕ: всегда захватывать locks в одном порядке
def thread_safe():
    with lock1:
        with lock2:
            # работа
```

### 3. Забытый join() — программа завершается раньше времени

```python
# ПЛОХО: программа может завершиться до окончания потока
t = Thread(target=long_task)
t.start()
# exit — поток может быть прерван!

# ХОРОШО: ждём завершения
t = Thread(target=long_task)
t.start()
t.join()  # Теперь точно дождёмся
```

### 4. Pickling в multiprocessing — lambda не работает

Данные между процессами передаются через pickle. Lambda-функции нельзя сериализовать:

```python
# ПЛОХО: PicklingError
pool.map(lambda x: x*2, items)

# ХОРОШО: обычная функция (определена на уровне модуля)
def double(x):
    return x * 2
pool.map(double, items)
```

---

## Выбор инструмента: резюме

```
┌─────────────────────┬──────────────────┬─────────────────────────┐
│ Задача              │ Инструмент       │ Почему                  │
├─────────────────────┼──────────────────┼─────────────────────────┤
│ Много HTTP запросов │ asyncio          │ Минимальный overhead,   │
│                     │                  │ масштабируется до 1000+ │
├─────────────────────┼──────────────────┼─────────────────────────┤
│ Параллельное чтение │ threading или    │ I/O-bound, GIL не       │
│ файлов              │ asyncio          │ мешает                  │
├─────────────────────┼──────────────────┼─────────────────────────┤
│ CPU-intensive       │ multiprocessing  │ Обход GIL, используем   │
│ вычисления          │                  │ все ядра                │
├─────────────────────┼──────────────────┼─────────────────────────┤
│ Унифицированный     │ concurrent.      │ Один API для threads    │
│ интерфейс           │ futures          │ и processes             │
└─────────────────────┴──────────────────┴─────────────────────────┘
```
