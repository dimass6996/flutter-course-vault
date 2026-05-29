---
tags: [dart, generics, types]
source_book: "Чернышев - Основы Dart / Dart By Example"
difficulty: "продвинутый"
---

# Generics в Dart

## Зачем

Generics обеспечивают **типобезопасность** на этапе компиляции. В Dart generics **реифицированные** — тип информация сохраняется в рантайме.

### Сравнение:
```python
# Python — type hints (не强制, стираются в рантайме)
from typing import List
def get_first(items: List[int]) -> int:
    return items[0]
```

```dart
// Dart — реифицированные generics
T getFirst<T>(List<T> items) => items.first;

// Тип T доступен в рантайме!
if (<int>[] is List<int>) print('true'); // true
```

### Ключевые отличия от C++:
- В C++ templates — это макросы, которые генерируют код для каждого типа
- В Dart generics — единый код с runtime type checks (как Java generics, но без type erasure)

### Ограничения:
```dart
// Констрейнты
T max<T extends Comparable<T>>(T a, T b) => a.compareTo(b) > 0 ? a : b;

// Не работает с примитивами как типами
// T getType<T>() => T; // Ошибка! T — не значение
```

### covariance / contravariance:
```dart
List<int> ints = [1, 2, 3];
List<num> nums = ints; // Ошибка! List<int> не является List<num>
// Но List<num> может содержать int — это covariance
```

(Чернышев, глава о дженериках; Dart By Example)
