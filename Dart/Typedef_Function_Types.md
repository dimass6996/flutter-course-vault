---
tags: [dart, types, functions]
source_book: "Чернышев - Основы Dart / Dart By Example"
difficulty: "продвинутый"
---

# Typedef в Dart

## Именование типов функций

`typedef` создаёт псевдоним для типа. Чаще всего — для типов функций.

### Зачем:
```dart
// Без typedef — тип функции каждый раз писать целиком
void processItems(List<String> items, void Function(String) callback) {
  for (var item in items) callback(item);
}

// С typedef — читаемо и переиспользуемо
typedef StringCallback = void Function(String);
typedef Predicate<T> = bool Function(T);

void processItems(List<String> items, StringCallback callback) {
  for (var item in items) callback(item);
}

// Generic typedef
Predicate<int> isEven = (n) => n % 2 == 0;
```

### Сравнение:
```python
# Python — typing.Callable
from typing import Callable
def process(items: list[str], callback: Callable[[str], None]): ...
```

```cpp
// C++ — using / typedef
using StringCallback = void(*)(const std::string&);
// или
typedef void(*StringCallback)(const std::string&);
```

### Использование в Flutter:
```dart
// Типы builder-функций
typedef WidgetBuilder = Widget Function(BuildContext context);
typedef IndexedWidgetBuilder = Widget Function(BuildContext context, int index);

// В BLoC
typedef BlocBuilder<S> = Widget Function(S state);
```

### Функции как объекты first-class:
```dart
// Функции — объекты, можно передавать, возвращать, хранить
var list = [1, 2, 3];
list.map((e) => e * 2).toList(); // map принимает Function

// Присваивание функции переменной
int Function(int) doubler = (x) => x * 2;
print(doubler(5)); // 10
```

(Чернышев, глава о typedef; Dart By Example)
