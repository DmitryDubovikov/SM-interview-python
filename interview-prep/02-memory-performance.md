# Память и производительность в Python

## Управление памятью

### Reference Counting — подсчёт ссылок

Python управляет памятью автоматически. Каждый объект имеет счётчик ссылок — сколько переменных на него указывают. Когда счётчик падает до нуля, память освобождается **сразу**, без задержек.

Это как библиотечная книга: пока кто-то её читает (есть ссылка), она на полке. Когда все вернули (refcount = 0), её можно убрать.

```python
import sys

a = [1, 2, 3]
print(sys.getrefcount(a))  # 2 (a + временная ссылка внутри getrefcount)

b = a  # Теперь две переменные указывают на один список
print(sys.getrefcount(a))  # 3

del b  # Убрали одну ссылку
print(sys.getrefcount(a))  # 2
```

**Когда объект удаляется:** как только refcount становится 0, память освобождается немедленно — не нужно ждать сборщика мусора.

### Проблема циклических ссылок

Reference counting не справляется, когда объекты ссылаются друг на друга. Даже если мы удалим все внешние ссылки, внутренние останутся, и refcount никогда не станет нулём.

```python
class Node:
    def __init__(self):
        self.ref = None

a = Node()
b = Node()
a.ref = b  # a ссылается на b
b.ref = a  # b ссылается на a — цикл!

del a, b  # Удалили переменные, но refcount обоих = 1 (друг на друга)
# Память НЕ освобождена! Reference counting не поможет.
```

Для таких случаев Python использует Garbage Collector.

### Garbage Collector — сборщик мусора

GC в Python работает по принципу **поколений** (generational GC). Идея простая: большинство объектов живут недолго (временные переменные), а некоторые — долго (глобальные структуры). Зачем проверять долгоживущие объекты каждый раз?

```
Поколение 0: Новые объекты → проверяется чаще всего
Поколение 1: Пережили 1 сборку → проверяется реже
Поколение 2: Долгоживущие → проверяется редко
```

Объект, переживший сборку, "повышается" в следующее поколение. GC ищет циклические ссылки и освобождает недостижимые объекты.

```python
import gc

# Пороги сборки — после скольких аллокаций запускается GC
print(gc.get_threshold())  # (700, 10, 10)
# 700 аллокаций → сборка gen0
# 10 сборок gen0 → сборка gen1
# 10 сборок gen1 → сборка gen2

# Ручная сборка мусора — обычно не нужна, но полезна для отладки
collected = gc.collect()
print(f"Собрано {collected} объектов")

# Статистика по поколениям
for i, stats in enumerate(gc.get_stats()):
    print(f"Поколение {i}: {stats}")

# Отключение GC — только для бенчмарков или специальных случаев
gc.disable()
gc.enable()
```

### Слабые ссылки (weakref)

Иногда нужна ссылка, которая **не удерживает** объект от удаления. Например, кэш: хотим хранить объект пока он нужен где-то ещё, но не хотим, чтобы кэш сам по себе держал объект в памяти.

Слабая ссылка (weak reference) не увеличивает refcount. Когда объект удаляется, слабая ссылка автоматически становится None.

```python
import weakref

class Cache:
    pass

obj = Cache()
weak = weakref.ref(obj)  # Создаём слабую ссылку

print(weak())  # <Cache object> — объект ещё жив
del obj        # Удаляем единственную сильную ссылку
print(weak())  # None — объект удалён, слабая ссылка "обнулилась"
```

**Когда использовать:** кэши, паттерн "наблюдатель" (observer), избежание циклических ссылок.

---

## __slots__ — экономия памяти

### Проблема: __dict__ занимает много места

По умолчанию Python хранит атрибуты объекта в словаре `__dict__`. Это гибко — можно добавлять атрибуты динамически — но словарь занимает ~100+ байт даже для пары атрибутов.

```python
class Regular:
    def __init__(self, x, y):
        self.x = x
        self.y = y

r = Regular(1, 2)
print(r.__dict__)  # {'x': 1, 'y': 2}
```

### Решение: __slots__

`__slots__` говорит Python: "у этого класса будут только эти атрибуты, и никакие другие". Python выделяет для них фиксированные слоты в памяти вместо словаря.

```python
class Slotted:
    __slots__ = ('x', 'y')  # Только эти атрибуты!

    def __init__(self, x, y):
        self.x = x
        self.y = y

s = Slotted(1, 2)
# s.__dict__  # AttributeError — нет __dict__!
# s.z = 3     # AttributeError — нельзя добавить новый атрибут!
```

### Когда это важно

Экономия на одном объекте небольшая, но при миллионах объектов разница огромная:

```python
import sys

class Regular:
    def __init__(self, x, y):
        self.x = x
        self.y = y

class Slotted:
    __slots__ = ('x', 'y')
    def __init__(self, x, y):
        self.x = x
        self.y = y

# getsizeof показывает не всю картину
r = Regular(1, 2)
s = Slotted(1, 2)

print(sys.getsizeof(r))  # ~48 bytes (сам объект)
print(sys.getsizeof(s))  # ~48 bytes

# Но у Regular есть ещё __dict__!
print(sys.getsizeof(r.__dict__))  # ~100+ bytes дополнительно

# При 1 миллионе объектов:
# Regular: ~150MB
# Slotted: ~50MB
```

### Ограничения __slots__

1. **Нельзя добавлять новые атрибуты** — только те, что в __slots__
2. **При наследовании нужно объявлять __slots__ в каждом классе:**

```python
class Parent:
    __slots__ = ('x',)

class Child(Parent):
    __slots__ = ('y',)  # Добавляем только НОВЫЕ слоты
    # Если не объявить __slots__, у Child будет __dict__
```

**Когда использовать:** классы данных с миллионами экземпляров (точки, координаты, записи БД).

---

## Профилирование памяти

### sys.getsizeof — быстрая оценка

Показывает размер **только самого объекта**, без вложенных:

```python
import sys

print(sys.getsizeof([]))       # 56 bytes — пустой список
print(sys.getsizeof([1,2,3]))  # 88 bytes — список с 3 указателями
print(sys.getsizeof({}))       # 64 bytes — пустой dict
print(sys.getsizeof("hello"))  # 54 bytes
```

**Подвох:** для вложенных структур показывает только размер "контейнера":

```python
lst = [[1,2,3], [4,5,6]]
sys.getsizeof(lst)  # ~72 bytes — только список указателей!
# Вложенные списки [1,2,3] и [4,5,6] не посчитаны
```

### tracemalloc — встроенный профайлер памяти

Встроен в Python, не нужно ничего устанавливать. Показывает, какие строки кода выделяют память:

```python
import tracemalloc

tracemalloc.start()  # Начинаем отслеживание

# Код для анализа
data = [i ** 2 for i in range(100000)]

snapshot = tracemalloc.take_snapshot()
top_stats = snapshot.statistics('lineno')

print("Топ-10 потребителей памяти:")
for stat in top_stats[:10]:
    print(stat)
```

Сравнение снапшотов — ищем утечки:

```python
snapshot1 = tracemalloc.take_snapshot()
# ... код, который подозреваем в утечке ...
snapshot2 = tracemalloc.take_snapshot()

diff = snapshot2.compare_to(snapshot1, 'lineno')
for stat in diff[:10]:
    print(stat)  # Покажет, где выросло потребление
```

### memory_profiler — построчный анализ

Внешняя библиотека, показывает потребление памяти для каждой строки:

```bash
pip install memory_profiler
```

```python
from memory_profiler import profile

@profile  # Декоратор включает профилирование
def my_func():
    a = [1] * 1000000    # Создаём большой список
    b = [2] * 2000000    # Ещё больше
    del b                 # Освобождаем
    return a

my_func()
```

Вывод покажет, сколько памяти добавила каждая строка:
```
Line #    Mem usage    Increment   Line Contents
     6     45.6 MiB      7.6 MiB       a = [1] * 1000000
     7     60.9 MiB     15.3 MiB       b = [2] * 2000000
     8     45.6 MiB    -15.3 MiB       del b
```

### pympler — глубокий анализ объектов

Считает **реальный** размер с учётом всех вложенных объектов:

```bash
pip install pympler
```

```python
from pympler import asizeof, tracker

# Реальный размер со всеми вложенными объектами
lst = [[1,2,3], [4,5,6]]
print(asizeof.asizeof(lst))  # Посчитает и вложенные списки!

# Трекер изменений — что выросло?
tr = tracker.SummaryTracker()
# ... твой код ...
tr.print_diff()  # Покажет, какие типы объектов добавились
```

---

## Профилирование производительности

### cProfile — встроенный профайлер времени

Показывает, сколько времени занимает каждая функция. Встроен в Python:

```bash
# Из командной строки — самый простой способ
python -m cProfile -s cumtime script.py
```

```python
import cProfile
import pstats

def slow_function():
    total = 0
    for i in range(1000000):
        total += i ** 2
    return total

# Программный запуск профайлера
profiler = cProfile.Profile()
profiler.enable()

slow_function()

profiler.disable()
stats = pstats.Stats(profiler)
stats.sort_stats('cumulative')  # Сортируем по общему времени
stats.print_stats(10)           # Топ-10 функций
```

**Совет:** cProfile добавляет overhead, времена будут чуть больше реальных.

### line_profiler — построчное время

Показывает время выполнения **каждой строки**. Полезно когда знаешь, какая функция медленная, но не знаешь почему:

```bash
pip install line_profiler
```

```python
@profile  # Декоратор от line_profiler
def slow_function():
    total = 0
    for i in range(1000000):
        total += i ** 2
    return total
```

Запуск:
```bash
kernprof -l -v script.py
```

### timeit — микробенчмарки

Для сравнения двух способов сделать одно и то же. Запускает код много раз и усредняет:

```python
import timeit

# Что быстрее — list comprehension или list(range)?
print(timeit.timeit('[i for i in range(1000)]', number=10000))
print(timeit.timeit('list(range(1000))', number=10000))

# С подготовкой (setup выполняется один раз)
setup = "data = list(range(10000))"
print(timeit.timeit('5000 in data', setup=setup, number=10000))  # O(n)
print(timeit.timeit('5000 in set(data)', setup=setup, number=10000))  # O(1)
```

---

## Оптимизация

### String Interning — переиспользование строк

Python автоматически переиспользует одинаковые короткие строки. Две переменные с одинаковым значением указывают на **один объект** в памяти:

```python
a = "hello"
b = "hello"
print(a is b)  # True — это один и тот же объект!
```

Но для длинных строк или строк с пробелами это не гарантировано:

```python
a = "hello world!"
b = "hello world!"
print(a is b)  # Может быть False
```

Можно принудительно интернировать строки через `sys.intern()`:

```python
import sys
a = sys.intern("hello world!")
b = sys.intern("hello world!")
print(a is b)  # True — гарантированно один объект
```

**Когда полезно:** словари с повторяющимися строковыми ключами, обработка логов с повторяющимися сообщениями.

### Кэширование с lru_cache и cache

Если функция много раз вызывается с одними и теми же аргументами, результат можно закэшировать. Python запомнит "для этих аргументов результат такой" и не будет пересчитывать.

```python
from functools import lru_cache, cache

# lru_cache — с ограничением размера кэша
# LRU = Least Recently Used — старые записи вытесняются
@lru_cache(maxsize=128)
def fibonacci(n: int) -> int:
    if n < 2:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)

# cache (Python 3.9+) — без ограничения размера
# Проще, но может съесть много памяти
@cache
def factorial(n: int) -> int:
    if n <= 1:
        return 1
    return n * factorial(n - 1)
```

Можно посмотреть статистику и очистить кэш:

```python
print(fibonacci.cache_info())
# CacheInfo(hits=28, misses=31, maxsize=128, currsize=31)
# hits — сколько раз вернули из кэша
# misses — сколько раз пришлось вычислять

fibonacci.cache_clear()  # Очистить кэш
```

### Генераторы вместо списков

Если нужно обработать данные один раз — не создавай весь список в памяти:

```python
# ПЛОХО: создаёт список из миллиона элементов
def get_squares_list(n):
    return [i ** 2 for i in range(n)]

# ХОРОШО: генерирует по одному элементу
def get_squares_gen(n):
    for i in range(n):
        yield i ** 2

# Ещё короче — generator expression
squares = (i ** 2 for i in range(n))
```

### Правильные структуры данных

Выбор структуры данных критичен для производительности:

```python
# Проверка "есть ли элемент?"
items_list = list(range(10000))
items_set = set(range(10000))

5000 in items_list  # O(n) — перебор всех элементов
5000 in items_set   # O(1) — мгновенно по хэшу

# Подсчёт элементов — не пиши цикл, используй Counter
from collections import Counter
words = ["a", "b", "a", "c", "a", "b"]
Counter(words)  # Counter({'a': 3, 'b': 2, 'c': 1})

# Очередь с двух сторон — deque вместо list
from collections import deque
d = deque()
d.append(1)     # O(1)
d.appendleft(2) # O(1) — для list было бы O(n)!
```

---

## Поиск утечек памяти

### Типичные причины утечек

**1. Глобальные кэши без ограничений**

Самая частая причина — кэш, который растёт бесконечно:

```python
# ПЛОХО — кэш будет расти вечно
_cache = {}
def get_data(key):
    if key not in _cache:
        _cache[key] = expensive_compute(key)
    return _cache[key]

# ХОРОШО — ограничиваем размер
@lru_cache(maxsize=1000)
def get_data(key):
    return expensive_compute(key)
```

**2. Циклические ссылки с __del__**

В старых версиях Python GC не мог собрать циклы, если у объекта был метод `__del__`. В Python 3.4+ это исправлено, но лучше избегать `__del__`:

```python
class Leaky:
    def __del__(self):
        pass  # В старых Python GC не мог собрать циклы с __del__
```

**3. Замыкания, удерживающие объекты**

Классическая ошибка с lambda в цикле:

```python
def create_callbacks(items):
    callbacks = []
    for item in items:
        # ПЛОХО: все lambda ссылаются на ОДНУ переменную item
        # После цикла item = последний элемент
        callbacks.append(lambda: print(item))
    return callbacks

# ХОРОШО: захватываем значение через default argument
def create_callbacks(items):
    callbacks = []
    for item in items:
        callbacks.append(lambda x=item: print(x))  # x=item копирует значение
    return callbacks
```

### Диагностика с gc

Модуль gc помогает найти проблемные объекты:

```python
import gc

# Включаем отладочный вывод
gc.set_debug(gc.DEBUG_LEAK)

# Находим объекты, которые GC не смог собрать
gc.collect()
print(gc.garbage)  # Список "несобираемых" объектов

# Кто ссылается на объект? Полезно для поиска утечек
obj = SomeObject()
print(gc.get_referrers(obj))  # Все объекты, которые ссылаются на obj
```

---

## Быстрые советы для интервью

| Проблема | Решение |
|----------|---------|
| Много объектов одного типа | `__slots__` |
| Повторяющиеся вычисления | `@lru_cache` / `@cache` |
| Большие списки | Генераторы |
| Медленный `in` | `set` вместо `list` |
| Утечка памяти | `tracemalloc`, `gc.get_referrers()` |
| Медленный код | `cProfile`, потом `line_profiler` |
| Много одинаковых строк | `sys.intern()` |

### Что спрашивают на интервью

1. **Как работает GC в Python?**
   - Основа: reference counting (счётчик ссылок)
   - Для циклических ссылок: generational GC (3 поколения)

2. **Что такое __slots__?**
   - Фиксированный набор атрибутов вместо __dict__
   - Экономит память, но нельзя добавлять новые атрибуты

3. **Как найти утечку памяти?**
   - tracemalloc: снапшоты, сравнение, поиск роста
   - gc.get_referrers(): кто держит ссылку на объект

4. **Разница lru_cache и cache?**
   - lru_cache: с ограничением (maxsize), вытесняет старые
   - cache: без ограничения, может съесть всю память
