# Пайплайны в Python

Пайплайн — это цепочка операций, где выход одной становится входом следующей. В Python пайплайны часто строят на генераторах: данные текут через цепочку, обрабатываясь по одному элементу за раз. Это экономит память — не нужно загружать всё сразу.

## itertools — инструменты для итераторов

Модуль `itertools` — швейцарский нож для работы с итераторами. Все функции ленивые: не создают списки в памяти, а генерируют элементы по запросу.

### Бесконечные итераторы

Иногда нужен итератор без конца — для нумерации, циклического перебора или генерации тестовых данных:

```python
from itertools import count, cycle, repeat

# count — бесконечный счётчик, как range без конца
for i in count(10, 2):  # начинаем с 10, шаг 2: 10, 12, 14, ...
    if i > 20:
        break
    print(i)

# cycle — бесконечно повторяет последовательность
# Удобно для чередования (round-robin)
colors = cycle(['red', 'green', 'blue'])
for _ in range(5):
    print(next(colors))  # red, green, blue, red, green

# repeat — повторяет одно значение
list(repeat('x', 3))  # ['x', 'x', 'x']
# Без второго аргумента — бесконечно
```

### Комбинаторы — объединение и нарезка

Эти функции комбинируют итераторы или "нарезают" их:

**chain** — склеивает несколько итераторов в один. Как `+` для списков, но ленивый:

```python
from itertools import chain, islice, zip_longest

list(chain([1, 2], [3, 4], [5]))  # [1, 2, 3, 4, 5]

# chain.from_iterable — когда итераторы уже в списке
nested = [[1, 2], [3, 4], [5]]
list(chain.from_iterable(nested))  # [1, 2, 3, 4, 5]
```

**islice** — срез для итераторов. Обычный `[start:stop]` не работает с генераторами, а `islice` работает:

```python
gen = (x**2 for x in range(100))
list(islice(gen, 5))      # первые 5: [0, 1, 4, 9, 16]
list(islice(gen, 2, 5))   # элементы 2-4: [25, 36, 49] (генератор продолжил!)
```

**zip_longest** — как `zip`, но не обрезает по короткому, а дополняет:

```python
list(zip_longest([1, 2, 3], ['a', 'b'], fillvalue='?'))
# [(1, 'a'), (2, 'b'), (3, '?')]
```

### Группировка и фильтрация

**groupby** — группирует **последовательные** одинаковые элементы. Важно: работает только с уже отсортированными данными!

```python
from itertools import groupby, filterfalse, takewhile, dropwhile

# Данные должны быть отсортированы по ключу группировки
data = [('a', 1), ('a', 2), ('b', 3), ('b', 4)]
for key, group in groupby(data, key=lambda x: x[0]):
    print(key, list(group))
# a [('a', 1), ('a', 2)]
# b [('b', 3), ('b', 4)]

# Если не отсортировать — будет несколько групп с одним ключом!
```

**takewhile / dropwhile** — берёт/пропускает элементы пока условие истинно:

```python
# takewhile — берём пока условие True, потом СТОП
list(takewhile(lambda x: x < 5, [1, 3, 5, 2, 1]))  # [1, 3]
# Остановились на 5, даже 2 и 1 в конце не взяли

# dropwhile — пропускаем пока условие True, потом берём ВСЁ
list(dropwhile(lambda x: x < 5, [1, 3, 5, 2, 1]))  # [5, 2, 1]
```

**filterfalse** — противоположность filter (оставляет элементы, для которых функция вернула False):

```python
list(filterfalse(lambda x: x % 2, range(10)))  # [0, 2, 4, 6, 8]
# x % 2 даёт True для нечётных, filterfalse их отбрасывает
```

### tee — клонирование итератора

Генератор можно пройти только один раз. `tee` создаёт независимые копии:

```python
from itertools import tee

gen = (x**2 for x in range(5))
gen1, gen2 = tee(gen, 2)  # 2 независимые копии

list(gen1)  # [0, 1, 4, 9, 16]
list(gen2)  # [0, 1, 4, 9, 16] — та же последовательность
```

**Осторожно:** `tee` хранит элементы в памяти пока все копии их не прочитают. Если итераторы сильно расходятся — память будет расти.

### Комбинаторика

Функции для генерации всех возможных комбинаций:

```python
from itertools import product, permutations, combinations, combinations_with_replacement

# product — декартово произведение (все пары)
list(product([1, 2], ['a', 'b']))
# [(1, 'a'), (1, 'b'), (2, 'a'), (2, 'b')]

# repeat — для product с самим собой
list(product(range(2), repeat=3))  # все комбинации 0/1 длины 3
# [(0,0,0), (0,0,1), (0,1,0), (0,1,1), (1,0,0), ...]

# permutations — все перестановки (порядок важен)
list(permutations([1, 2, 3], 2))
# [(1, 2), (1, 3), (2, 1), (2, 3), (3, 1), (3, 2)]

# combinations — комбинации без повторений (порядок не важен)
list(combinations([1, 2, 3], 2))
# [(1, 2), (1, 3), (2, 3)] — нет (2, 1), потому что это то же что (1, 2)

# combinations_with_replacement — с повторениями
list(combinations_with_replacement([1, 2], 2))
# [(1, 1), (1, 2), (2, 2)]
```

### accumulate — накопление результатов

Как `reduce`, но возвращает все промежуточные результаты:

```python
from itertools import accumulate
import operator

# По умолчанию — нарастающая сумма
list(accumulate([1, 2, 3, 4]))  # [1, 3, 6, 10]
# 1, 1+2=3, 3+3=6, 6+4=10

# С другой операцией — нарастающее произведение
list(accumulate([1, 2, 3, 4], operator.mul))  # [1, 2, 6, 24]

# С начальным значением (Python 3.8+)
list(accumulate([1, 2, 3], initial=10))  # [10, 11, 13, 16]
```

---

## functools — функциональные инструменты

### reduce — свёртка списка в одно значение

`reduce` применяет функцию к парам элементов, сворачивая список в одно значение. Читается справа налево: `reduce(f, [a,b,c,d]) = f(f(f(a,b),c),d)`

```python
from functools import reduce

# Сумма элементов
reduce(lambda x, y: x + y, [1, 2, 3, 4])  # 10
# ((1+2)+3)+4 = 10

# С начальным значением — оно становится первым аргументом
reduce(lambda x, y: x + y, [1, 2, 3], 100)  # 106
# (((100+1)+2)+3) = 106

# Поиск максимума
reduce(lambda x, y: x if x > y else y, [3, 1, 4, 1, 5])  # 5

# Flatten — развернуть вложенный список
nested = [[1, 2], [3, 4], [5]]
reduce(lambda x, y: x + y, nested, [])  # [1, 2, 3, 4, 5]
```

### partial — зафиксировать часть аргументов

`partial` создаёт новую функцию с предустановленными аргументами. Удобно для callbacks и адаптации функций:

```python
from functools import partial

def power(base, exponent):
    return base ** exponent

# Фиксируем exponent, получаем новые функции
square = partial(power, exponent=2)
cube = partial(power, exponent=3)

square(5)  # 25
cube(3)    # 27

# Практический пример: настроенный json.dumps
import json
dump_pretty = partial(json.dumps, indent=2, ensure_ascii=False)
print(dump_pretty({"name": "Иван"}))  # Красивый JSON с кириллицей
```

### wraps — сохранение метаданных в декораторе

Когда пишешь декоратор, wrapper-функция "затирает" имя и документацию оригинала. `@wraps` это исправляет:

```python
from functools import wraps

def my_decorator(func):
    @wraps(func)  # Копирует __name__, __doc__ из func в wrapper
    def wrapper(*args, **kwargs):
        print("Before")
        return func(*args, **kwargs)
    return wrapper

@my_decorator
def greet(name):
    """Say hello to someone"""
    return f"Hello, {name}"

print(greet.__name__)  # 'greet' (без @wraps было бы 'wrapper')
print(greet.__doc__)   # 'Say hello to someone'
```

### singledispatch — перегрузка функции по типу аргумента

Позволяет создать разные реализации функции для разных типов. Как перегрузка в Java/C++, но в рантайме:

```python
from functools import singledispatch

@singledispatch
def process(data):
    """Базовая реализация — для неизвестных типов"""
    raise NotImplementedError(f"Cannot process {type(data)}")

@process.register(str)
def _(data):
    """Обработка строк"""
    return data.upper()

@process.register(list)
def _(data):
    """Обработка списков — рекурсивно"""
    return [process(item) for item in data]

@process.register(int)
@process.register(float)  # Можно несколько типов
def _(data):
    """Обработка чисел"""
    return data * 2

process("hello")  # "HELLO"
process([1, 2])   # [2, 4]
process(3.14)     # 6.28
```

---

## Паттерны пайплайнов

### Генераторный пайплайн

Классический паттерн: цепочка генераторов, каждый делает одно преобразование. Данные "текут" через пайплайн по одному элементу, память O(1):

```python
def read_lines(filename):
    """Шаг 1: читаем файл построчно"""
    with open(filename) as f:
        for line in f:
            yield line.strip()

def filter_non_empty(lines):
    """Шаг 2: убираем пустые строки"""
    for line in lines:
        if line:
            yield line

def parse_json(lines):
    """Шаг 3: парсим JSON"""
    import json
    for line in lines:
        yield json.loads(line)

def filter_active(records):
    """Шаг 4: оставляем только активные"""
    for record in records:
        if record.get('active'):
            yield record

# Собираем пайплайн — каждый генератор принимает предыдущий
def process_file(filename):
    lines = read_lines(filename)
    lines = filter_non_empty(lines)
    records = parse_json(lines)
    records = filter_active(records)
    return records

# Используем — память не зависит от размера файла!
for record in process_file("data.jsonl"):
    print(record)
```

### Паттерн Pipe — оператор |

Можно сделать синтаксис как в Unix shell (`data | filter | transform`):

```python
class Pipe:
    """Обёртка для пайплайна с оператором |"""
    def __init__(self, value):
        self.value = value

    def __or__(self, func):
        """Оператор | применяет функцию"""
        return Pipe(func(self.value))

    def __repr__(self):
        return f"Pipe({self.value})"

# Использование — читается как поток данных слева направо
result = (
    Pipe([1, 2, 3, 4, 5])
    | (lambda x: [i * 2 for i in x])      # умножить на 2
    | (lambda x: [i for i in x if i > 4]) # отфильтровать > 4
    | sum                                   # просуммировать
)
print(result.value)  # 18
```

### Функциональная композиция

Создаём новую функцию из нескольких:

```python
from functools import reduce

def compose(*funcs):
    """compose(f, g, h)(x) == f(g(h(x))) — справа налево"""
    return reduce(lambda f, g: lambda x: f(g(x)), funcs)

def pipe(*funcs):
    """pipe(f, g, h)(x) == h(g(f(x))) — слева направо"""
    return reduce(lambda f, g: lambda x: g(f(x)), funcs)

# Пример
double = lambda x: x * 2
add_one = lambda x: x + 1
square = lambda x: x ** 2

process = pipe(double, add_one, square)  # сначала double, потом add_one, потом square
process(3)  # ((3 * 2) + 1) ** 2 = 49
```

### Map-Filter-Reduce

Классический функциональный паттерн: преобразовать → отфильтровать → свернуть:

```python
from functools import reduce

data = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

# Функциональный стиль — читается изнутри наружу
result = reduce(
    lambda acc, x: acc + x,          # reduce: сложить всё
    filter(lambda x: x % 2 == 0,     # filter: только чётные
           map(lambda x: x ** 2,      # map: возвести в квадрат
               data))
)
# 4 + 16 + 36 + 64 + 100 = 220

# То же самое через comprehension — читается проще
result = sum(x ** 2 for x in data if x % 2 == 0)
```

---

## Практические примеры

### Обработка больших файлов чанками

Когда файл не влезает в память, обрабатываем порциями:

```python
from itertools import islice

def chunked(iterable, size):
    """Разбивает итератор на чанки заданного размера"""
    it = iter(iterable)
    while chunk := list(islice(it, size)):  # walrus operator (Python 3.8+)
        yield chunk

# Обработка файла по 1000 строк за раз
with open("large_file.txt") as f:
    for chunk in chunked(f, 1000):
        process_batch(chunk)  # обрабатываем порцию
```

### Параллельная обработка с пайплайном

Комбинируем пайплайн с многопоточностью:

```python
from concurrent.futures import ThreadPoolExecutor

def parallel_map(func, iterable, workers=4, chunk_size=100):
    """Параллельный map: обрабатываем чанки в нескольких потоках"""
    with ThreadPoolExecutor(max_workers=workers) as executor:
        for chunk in chunked(iterable, chunk_size):
            yield from executor.map(func, chunk)
```

### Скользящее окно (sliding window)

Для анализа последовательностей — смотрим на N соседних элементов:

```python
from collections import deque
from itertools import islice

def sliding_window(iterable, n):
    """Возвращает кортежи из n последовательных элементов"""
    it = iter(iterable)
    # Инициализируем окно первыми n элементами
    window = deque(islice(it, n), maxlen=n)
    if len(window) == n:
        yield tuple(window)
    # Двигаем окно — добавляем новый элемент, старый автоматически удаляется
    for x in it:
        window.append(x)
        yield tuple(window)

list(sliding_window([1, 2, 3, 4, 5], 3))
# [(1, 2, 3), (2, 3, 4), (3, 4, 5)]
```

---

## Резюме

| Задача | Инструмент |
|--------|------------|
| Объединить итераторы | `itertools.chain` |
| Срез итератора | `itertools.islice` |
| Группировка | `itertools.groupby` (данные должны быть отсортированы!) |
| Клонирование итератора | `itertools.tee` |
| Декартово произведение | `itertools.product` |
| Накопление | `itertools.accumulate` |
| Свёртка в одно значение | `functools.reduce` |
| Зафиксировать аргументы | `functools.partial` |
| Перегрузка по типу | `functools.singledispatch` |
