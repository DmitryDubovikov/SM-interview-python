# Asyncio в Python

## Основные концепции

### Event Loop — сердце asyncio

Event loop (цикл событий) — это центральный механизм asyncio, который управляет всеми асинхронными операциями. Представь его как диспетчера в аэропорту, который координирует взлёт и посадку самолётов, но не ждёт пока один самолёт приземлится, чтобы разрешить взлёт другому.

**Как работает event loop:**
1. Получает задачи из очереди
2. Выполняет задачу до первой точки ожидания (`await`)
3. При `await` переключается на другую готовую задачу (не блокируется)
4. Возобновляет задачу когда I/O завершён

**Ключевой момент:** в отличие от threads, переключение между задачами происходит только в точках `await`. Это называется **кооперативная многозадачность** — задачи сами "уступают" управление, а не прерываются принудительно. Это делает код предсказуемым: между двумя `await` код выполняется атомарно.

```python
import asyncio

# Python 3.7+: предпочтительный способ запуска
# asyncio.run() создаёт event loop, запускает корутину и закрывает loop
asyncio.run(main())

# Под капотом (не используй напрямую без необходимости):
loop = asyncio.get_event_loop()
loop.run_until_complete(main())
loop.close()
```

---

### async/await — синтаксис асинхронности

`async def` объявляет корутину — специальную функцию, которая может приостанавливать своё выполнение. `await` — это точка, где корутина говорит event loop'у: "я жду I/O, можешь пока заняться другими делами".

**Важно понимать:** корутина сама по себе ничего не делает. Когда ты вызываешь `async def` функцию, она возвращает объект корутины, но код внутри не выполняется. Это как получить билет в кино — ты ещё не смотришь фильм, пока не сядешь в зал.

```python
async def fetch_data(url: str) -> dict:
    """async def создаёт корутину — функцию, которая может 'засыпать'"""
    # async with — асинхронный контекстный менеджер
    async with aiohttp.ClientSession() as session:
        async with session.get(url) as response:
            # await — точка переключения, здесь мы ждём ответа от сервера
            # но event loop в это время может выполнять другие задачи
            return await response.json()

# Корутину нужно запустить через await (внутри другой корутины)
# или через asyncio.run() (из синхронного кода)
result = await fetch_data("https://api.example.com")
```

**Ограничение:** `await` можно использовать только внутри `async def`. Это логично — только асинхронная функция может "засыпать".

---

### Корутины vs Таски — в чём разница

Корутина — это "заготовка" или "рецепт". Она описывает что делать, но сама по себе не выполняется. Task — это корутина, запланированная к выполнению в event loop. Аналогия: корутина — это рецепт торта, а task — это когда повар уже начал его готовить.

**Зачем нужны таски?** Когда ты делаешь `await coro()`, ты ждёшь её завершения. Но что если ты хочешь запустить несколько корутин одновременно? Создаёшь таски — они сразу начинают выполняться, и ты можешь дождаться их результатов позже.

```python
async def my_coroutine():
    await asyncio.sleep(1)
    return "done"

# Корутина — это "заготовка", она не выполняется сама
coro = my_coroutine()  # ничего не происходит, код внутри НЕ запускается

# Task — это обёртка, которая планирует выполнение в event loop
# create_task() говорит: "начни выполнять эту корутину прямо сейчас"
task = asyncio.create_task(my_coroutine())  # начинает выполнение немедленно
result = await task  # ждём результата (возможно, уже готов)
```

---

## Базовые паттерны

### Последовательное выполнение — когда порядок важен

Самый простой паттерн: делаем одно, потом другое. Используй когда результат первой операции нужен для второй, или когда порядок принципиален.

**Минус:** общее время = сумма времён всех операций. Если каждый запрос занимает 1 секунду, три запроса займут 3 секунды.

```python
async def main():
    result1 = await fetch_data("url1")  # ждём 1 сек
    result2 = await fetch_data("url2")  # потом ещё 1 сек
    return [result1, result2]
# Общее время: time(url1) + time(url2) = 2 сек
```

---

### Параллельное выполнение с gather — максимум скорости

`asyncio.gather()` запускает несколько корутин одновременно и ждёт завершения всех. Это самый частый паттерн для параллельных I/O операций.

**Когда использовать:** когда операции независимы друг от друга и можно выполнять их одновременно. Например, загрузить данные из трёх разных API.

**Важно:** gather возвращает результаты в том же порядке, в каком ты передал корутины, независимо от того, какая завершилась первой.

```python
async def main():
    # Все три запроса выполняются одновременно
    results = await asyncio.gather(
        fetch_data("url1"),
        fetch_data("url2"),
        fetch_data("url3"),
    )
    return results  # [result1, result2, result3] — порядок сохранён
# Общее время: max(time(url1), time(url2), time(url3))
# Если каждый по 1 сек — общее время ~1 сек, а не 3!
```

---

### gather с обработкой ошибок — не падать при первой неудаче

По умолчанию, если одна из корутин в gather падает с исключением, весь gather падает. Параметр `return_exceptions=True` меняет поведение: вместо исключения в списке результатов будет объект исключения.

**Когда использовать:** когда хочешь получить все успешные результаты, даже если часть запросов упала. Например, загрузка картинок — если одна не загрузилась, показываем остальные.

```python
results = await asyncio.gather(
    fetch_data("url1"),
    fetch_data("bad_url"),  # этот запрос упадёт
    return_exceptions=True  # вместо raise вернёт исключение как значение
)

# Теперь results = [result1, ConnectionError(...)]
# Проверяем каждый результат:
for result in results:
    if isinstance(result, Exception):
        print(f"Error: {result}")
    else:
        print(f"Success: {result}")
```

---

### create_task для фоновых задач

Иногда нужно запустить что-то в фоне и не ждать результата сразу. Например, периодическая отправка heartbeat, логирование, или очистка кэша. `create_task()` запускает корутину и сразу возвращает управление.

**Важно:** храни ссылку на task! Если потеряешь ссылку, task может быть собран garbage collector'ом и не завершится. Также не забудь отменить фоновые задачи при завершении программы.

```python
async def background_job():
    """Фоновая задача — работает пока её не отменят"""
    while True:
        await asyncio.sleep(60)
        print("Background tick")

async def main():
    # Запускаем фоновую задачу — она начнёт работать немедленно
    task = asyncio.create_task(background_job())

    # Продолжаем основную логику, фоновая задача работает параллельно
    await do_main_work()

    # Перед выходом — отменяем фоновую задачу
    task.cancel()
    try:
        await task  # ждём завершения (получим CancelledError)
    except asyncio.CancelledError:
        pass  # ожидаемо, всё ок
```

---

## Python 3.11+ фичи

### TaskGroup — структурированный concurrency

**Проблема gather:** если одна задача упала, остальные продолжают выполняться. Это может быть нежелательно — зачем продолжать запросы, если один уже показал что сервер недоступен?

**TaskGroup** решает эту проблему: при ошибке в любой задаче все остальные автоматически отменяются. Это называется "структурированный concurrency" — все задачи привязаны к блоку `async with` и гарантированно завершатся (успешно или нет) к его концу.

**Преимущества TaskGroup:**
- Автоматическая отмена всех задач при ошибке в любой из них
- Нельзя "забыть" await — задачи автоматически awaited при выходе из блока
- Все исключения собираются в ExceptionGroup (не теряются)

```python
# Python 3.11+
async def main():
    async with asyncio.TaskGroup() as tg:
        task1 = tg.create_task(fetch_data("url1"))
        task2 = tg.create_task(fetch_data("url2"))
        task3 = tg.create_task(fetch_data("url3"))
    # Здесь все три задачи гарантированно завершены
    # Если url2 упал — url1 и url3 автоматически отменены
    # Выбросится ExceptionGroup со всеми ошибками
```

---

### ExceptionGroup и except* — ловим множественные ошибки

Когда несколько задач падают одновременно, их исключения собираются в `ExceptionGroup`. Python 3.11 добавил новый синтаксис `except*` для их обработки.

**Ключевое отличие от обычного except:** `except*` ловит подмножество исключений определённого типа. Если в группе были и ValueError, и TypeError, блок `except* ValueError` поймает только ValueError, а TypeError пробросится дальше.

```python
# Python 3.11+
async def main():
    try:
        async with asyncio.TaskGroup() as tg:
            tg.create_task(might_fail_1())  # может бросить ValueError
            tg.create_task(might_fail_2())  # может бросить TypeError
    except* ValueError as eg:
        # eg — это ExceptionGroup, содержащий только ValueError
        # eg.exceptions — список всех ValueError
        for exc in eg.exceptions:
            print(f"ValueError: {exc}")
    except* TypeError as eg:
        for exc in eg.exceptions:
            print(f"TypeError: {exc}")
    # Если были другие типы исключений — они пробросятся выше
```

---

### asyncio.timeout — таймауты стали проще

До Python 3.11 для таймаутов использовали `asyncio.wait_for()`. Это работало, но выглядело громоздко. Новый `asyncio.timeout()` — это context manager, который читается естественнее.

**Бонус:** таймаут можно динамически изменять через `reschedule()`. Полезно когда нужно продлить таймаут на основе промежуточных результатов.

```python
# Старый способ (работает, но менее читаемый)
try:
    result = await asyncio.wait_for(fetch_data(url), timeout=5.0)
except asyncio.TimeoutError:
    print("Timeout!")

# Python 3.11+: context manager — чётко видно область действия таймаута
async with asyncio.timeout(5.0):
    result = await fetch_data(url)
# Если не успели за 5 сек — TimeoutError

# Продвинутое использование: можно перенастроить таймаут на лету
async with asyncio.timeout(10.0) as cm:
    data = await get_initial_data()
    if data.needs_more_time:
        # Продлеваем таймаут на ещё 5 секунд от текущего момента
        cm.reschedule(asyncio.get_running_loop().time() + 5.0)
    await process_data(data)
```

---

### asyncio.Runner — один loop для нескольких корутин

`asyncio.run()` каждый раз создаёт новый event loop. Если нужно запустить несколько корутин в одном loop (например, в тестах), используй `Runner`.

**Когда полезно:**
- В тестах, когда нужно сохранять состояние между запусками корутин
- В REPL для интерактивной работы с async кодом
- Когда создание нового loop — дорогая операция

```python
# Runner переиспользует один event loop
with asyncio.Runner() as runner:
    result1 = runner.run(coro1())
    result2 = runner.run(coro2())  # тот же event loop, состояние сохраняется

# Без Runner пришлось бы делать:
# result1 = asyncio.run(coro1())  # создаёт loop
# result2 = asyncio.run(coro2())  # создаёт НОВЫЙ loop
```

---

## Практические паттерны

### Producer-Consumer — классика асинхронной обработки

Паттерн для обработки потока данных: один producer создаёт задачи, несколько consumers их обрабатывают. Используй `asyncio.Queue` — она безопасна для concurrent доступа.

**Типичные применения:**
- Обработка сообщений из очереди
- Web scraping (producer — генерирует URL, consumers — качают страницы)
- Пайплайны обработки данных

**Важный момент:** нужен механизм сигнализации о завершении. Классический способ — отправить `None` или специальный объект-маркер.

```python
async def producer(queue: asyncio.Queue) -> None:
    """Генерирует данные и кладёт в очередь"""
    for i in range(10):
        await queue.put(i)  # кладём данные
        await asyncio.sleep(0.1)  # имитация работы
    await queue.put(None)  # сигнал "данные закончились"

async def consumer(queue: asyncio.Queue, name: str) -> None:
    """Берёт данные из очереди и обрабатывает"""
    while True:
        item = await queue.get()  # ждём данные (не блокирует event loop)
        if item is None:
            queue.put_nowait(None)  # передаём сигнал другим consumers
            break
        print(f"{name} processing {item}")
        await asyncio.sleep(0.2)  # имитация обработки
        queue.task_done()  # сигнал что элемент обработан

async def main():
    queue = asyncio.Queue()  # потокобезопасная очередь

    # TaskGroup гарантирует что все задачи завершатся
    async with asyncio.TaskGroup() as tg:
        tg.create_task(producer(queue))
        tg.create_task(consumer(queue, "A"))  # два consumer'а
        tg.create_task(consumer(queue, "B"))  # обрабатывают параллельно
```

---

### Rate Limiting с Semaphore — не перегружаем сервер

Semaphore ограничивает количество одновременных операций. Это критически важно при работе с внешними API — без ограничения можно получить бан или исчерпать лимиты.

**Как работает:** Semaphore — это счётчик. `async with sem` уменьшает счётчик (если он > 0) или ждёт. При выходе из блока счётчик увеличивается. Если создать `Semaphore(10)`, максимум 10 корутин могут быть внутри `async with sem` одновременно.

```python
async def fetch_with_limit(
    sem: asyncio.Semaphore,
    session: aiohttp.ClientSession,
    url: str
) -> str:
    # async with sem — ждём пока семафор освободится
    async with sem:  # максимум N одновременных запросов
        async with session.get(url) as response:
            return await response.text()
    # при выходе из async with sem — слот освобождается

async def main():
    sem = asyncio.Semaphore(10)  # не больше 10 параллельных запросов
    urls = ["url1", "url2", ...]  # допустим, 1000 URL

    async with aiohttp.ClientSession() as session:
        # Создаём 1000 тасков, но одновременно работают максимум 10
        tasks = [fetch_with_limit(sem, session, url) for url in urls]
        results = await asyncio.gather(*tasks)
```

---

### Graceful Shutdown — корректное завершение

При получении сигнала завершения (Ctrl+C, SIGTERM от оркестратора) нужно корректно завершить все задачи: закрыть соединения, сохранить состояние, освободить ресурсы.

**Алгоритм:**
1. Перехватываем сигнал
2. Отменяем все активные задачи
3. Ждём их завершения (они должны обработать CancelledError)
4. Останавливаем event loop

```python
import signal

async def shutdown(signal, loop):
    """Graceful shutdown — завершаем всё корректно"""
    print(f"Received {signal.name}")

    # Получаем все задачи кроме текущей
    tasks = [t for t in asyncio.all_tasks() if t is not asyncio.current_task()]

    # Отменяем каждую задачу
    for task in tasks:
        task.cancel()

    # Ждём завершения всех задач (с подавлением CancelledError)
    await asyncio.gather(*tasks, return_exceptions=True)
    loop.stop()

async def main():
    loop = asyncio.get_running_loop()

    # Регистрируем обработчики сигналов SIGTERM и SIGINT (Ctrl+C)
    for sig in (signal.SIGTERM, signal.SIGINT):
        loop.add_signal_handler(
            sig,
            lambda s=sig: asyncio.create_task(shutdown(s, loop))
        )

    # Основная работа сервера
    await run_server()
```

---

### Отмена задач — правильная обработка CancelledError

Когда задачу отменяют через `task.cancel()`, она получает `CancelledError` в точке текущего `await`. Важно правильно обработать это исключение: освободить ресурсы и пробросить дальше.

**Критически важно:** после cleanup всегда пробрасывай `CancelledError` через `raise`. Если проглотишь исключение, задача не будет считаться отменённой и код, который её отменял, может зависнуть.

```python
async def cancellable_work():
    """Задача которая корректно обрабатывает отмену"""
    try:
        while True:
            await asyncio.sleep(1)  # здесь придёт CancelledError при отмене
            print("Working...")
    except asyncio.CancelledError:
        # Cleanup — освобождаем ресурсы
        print("Cleaning up...")
        # закрываем файлы, соединения и т.д.

        raise  # ВАЖНО: пробрасываем дальше!
        # Без raise задача "проглотит" отмену и это сломает логику

async def main():
    task = asyncio.create_task(cancellable_work())
    await asyncio.sleep(3)  # даём поработать
    task.cancel()  # отменяем

    try:
        await task  # ждём завершения (получим CancelledError)
    except asyncio.CancelledError:
        print("Task was cancelled")  # ожидаемо
```

---

## Интеграция с синхронным кодом

### run_in_executor — запуск блокирующего кода

Не весь код асинхронный. Иногда нужно вызвать синхронную библиотеку (работа с файлами, CPU-вычисления, legacy код). `run_in_executor()` выполняет синхронный код в отдельном потоке, не блокируя event loop.

**Важно:** executor по умолчанию использует `ThreadPoolExecutor`. Для CPU-bound задач лучше `ProcessPoolExecutor`, но помни про ограничения pickle (аргументы должны сериализоваться).

```python
import asyncio
from concurrent.futures import ThreadPoolExecutor

def blocking_io():
    """Синхронная блокирующая операция — например, чтение файла"""
    import time
    time.sleep(1)  # имитация блокирующего I/O
    return "done"

async def main():
    loop = asyncio.get_running_loop()

    # Запуск в default executor (ThreadPoolExecutor)
    # None = использовать default executor
    result = await loop.run_in_executor(None, blocking_io)

    # Или явно создаём свой executor с нужным числом потоков
    with ThreadPoolExecutor(max_workers=4) as pool:
        result = await loop.run_in_executor(pool, blocking_io)
```

---

### asyncio.to_thread — упрощённый синтаксис (Python 3.9+)

`to_thread()` — это shortcut для `run_in_executor(None, func)`. Код короче и читается лучше. Под капотом делает то же самое — выполняет функцию в ThreadPoolExecutor.

```python
# Вместо громоздкого run_in_executor:
# result = await loop.run_in_executor(None, blocking_io)

# Используй to_thread — проще и понятнее:
result = await asyncio.to_thread(blocking_io)

# С аргументами — они передаются в функцию:
result = await asyncio.to_thread(blocking_func, arg1, arg2, kwarg=value)
```

---

## Типичные ошибки

### 1. Забытый await

Самая частая ошибка новичков. Без `await` корутина не выполняется — ты получаешь объект корутины, а не результат. Python выдаст предупреждение, но код не упадёт — просто ничего не произойдёт.

```python
# ПЛОХО: корутина не выполнится, результат потеряется
async def main():
    fetch_data("url")  # RuntimeWarning: coroutine was never awaited
    # fetch_data вернул объект корутины, но мы его выбросили

# ХОРОШО: await запускает корутину и ждёт результата
async def main():
    result = await fetch_data("url")
```

---

### 2. Блокирующий код в async функции

Event loop работает в одном потоке. Если ты вызовешь `time.sleep(5)` — весь event loop остановится на 5 секунд. Все другие задачи не смогут выполняться.

**Правило:** внутри async функций используй только async-совместимые операции. Для блокирующего кода — `to_thread()` или `run_in_executor()`.

```python
# ПЛОХО: блокирует весь event loop на 5 секунд
async def bad():
    time.sleep(5)  # НИКОГДА так не делай!
    return "done"

# ХОРОШО: asyncio.sleep не блокирует event loop
async def good():
    await asyncio.sleep(5)  # event loop может выполнять другие задачи
    return "done"

# Если НУЖЕН блокирующий код — выноси в executor
async def also_good():
    await asyncio.to_thread(time.sleep, 5)  # выполняется в отдельном потоке
```

---

### 3. Создание задач без await

"Fire and forget" — опасный паттерн. Если функция завершится до завершения задачи, задача может быть отменена или собрана garbage collector'ом. Результат и ошибки потеряются.

```python
# ПЛОХО: задача может не завершиться
async def main():
    asyncio.create_task(some_work())  # "fire and forget"
    return  # main завершается, задача может быть отменена!

# ХОРОШО: всегда храни ссылку и дожидайся завершения
async def main():
    task = asyncio.create_task(some_work())  # храним ссылку
    # ... другая работа ...
    await task  # дожидаемся завершения
```

---

### 4. Неправильное использование gather

Корутины — ленивые, они не выполняются пока их не await'нут. Если создаёшь список корутин заранее, а gather вызываешь потом — они начнут выполняться только в момент gather, не раньше.

**Для максимальной параллельности:** создавай tasks сразу через `create_task()`. Они начнут выполняться немедленно, а gather просто дождётся результатов.

```python
# НЕОПТИМАЛЬНО: корутины не начнут выполняться до gather
coros = [fetch_data(url) for url in urls]
# ... тут проходит время, а корутины просто ждут ...
results = await asyncio.gather(*coros)  # только сейчас стартуют

# ОПТИМАЛЬНО: tasks начинают выполняться сразу при создании
tasks = [asyncio.create_task(fetch_data(url)) for url in urls]
# tasks уже выполняются параллельно!
results = await asyncio.gather(*tasks)  # просто собираем результаты
```

---

## Debugging

### Debug mode — находим проблемы

Debug mode включает дополнительные проверки и логирование. Полезно при разработке для поиска забытых await, медленных callbacks и других проблем.

```python
# Способ 1: параметр при запуске
asyncio.run(main(), debug=True)

# Способ 2: переменная окружения (для всех скриптов)
# PYTHONASYNCIODEBUG=1 python script.py
```

---

### Отслеживание медленных callbacks

Если callback выполняется дольше порога, asyncio залогирует предупреждение. По умолчанию порог 100ms. Помогает найти код, который блокирует event loop.

```python
loop = asyncio.get_event_loop()
loop.slow_callback_duration = 0.1  # логировать callbacks дольше 100ms
```

---

### Просмотр всех задач

Для отладки полезно видеть какие задачи сейчас выполняются. `all_tasks()` возвращает множество всех активных задач в текущем event loop.

```python
# Все активные задачи
for task in asyncio.all_tasks():
    print(task.get_name(), task.get_coro())

# Текущая задача (та, которая сейчас выполняется)
current = asyncio.current_task()
```

---

## Резюме: когда использовать asyncio

**✅ Используй asyncio когда:**
- Много I/O операций (HTTP запросы, базы данных, файлы)
- Нужна высокая конкурентность (сотни/тысячи одновременных соединений)
- Работаешь с async библиотеками (aiohttp, asyncpg, aioboto3)
- Пишешь сетевые сервисы (web servers, chat servers)

**❌ НЕ используй asyncio когда:**
- CPU-bound задачи (вычисления) — используй multiprocessing
- Простой скрипт с 2-3 запросами — requests проще
- Все библиотеки синхронные — придётся всё оборачивать в to_thread
- Команда не знает async — код станет сложнее поддерживать

**Правило выбора:** asyncio даёт выигрыш когда программа много ждёт I/O и может делать что-то полезное во время ожидания. Если ждать нечего (CPU-bound) или операций мало — overhead от asyncio не окупится.
