---
tags: [dart, types, records]
source_book: "Чернышев - Основы Dart 3"
difficulty: "продвинутый"
---

# Records в Dart 3

## Что это

**Records** — это анонимные, иммутабельные, структурированные типы данных. Впервые в Dart 3.

### Синтаксис:
```dart
// Positional
var record = (1, 'hello', 3.14);
print(record.$1); // 1
print(record.$2); // 'hello'

// Named
var user = (name: 'John', age: 30);
print(user.name); // John

// Mixed
var mixed = (1, name: 'John', 3.14);
```

### Сравнение:
```python
# Python — namedtuple (аналог)
from collections import namedtuple
User = namedtuple('User', ['name', 'age'])
user = User('John', 30)

# Python 3.10+ — нет прямого аналога Records
# Но tuple unpacking похоже
name, age = ('John', 30)
```

```cpp
// C++ — struct (похоже, но именованное)
struct Record { int x; std::string name; };
```

### Ключевые особенности:
- **Иммутабельные** — нельзя изменить после создания
- **Типобезопасные** — каждый field имеет свой тип
- **Анонимные** — не нужно объявлять класс/struct
- **Pattern matching** — работают с `switch`/`case`
- Можно возвращать из функций вместо создания класса

### Использование с pattern matching:
```dart
(String, int) getUser() => ('John', 30);

var (name, age) = getUser(); // Деструктуризация
```

### Records vs Map:
- Records: фиксированные поля, типы известны компилятору
- Map: динамические ключи, типы проверяются в рантайме

(Чернышев, глава о records)
