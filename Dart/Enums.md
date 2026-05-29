---
tags: [dart, types, enum]
source_book: "Чернышев - Основы Dart 3"
difficulty: "базовый"
---

# Enum в Dart

## Перечисления

Enum — тип с фиксированным набором константных значений.

### Базовый синтаксис:
```dart
enum Color { red, green, blue }

var c = Color.red;
print(c.name);       // 'red' (Dart 2.15+)
print(c.index);      // 0
print(Color.values); // [Color.red, Color.green, Color.blue]
```

### Enhanced enums (Dart 2.17+):
Enum в Dart — это полноценные классы! Могут иметь поля, методы, конструкторы:

```dart
enum Planet {
  mercury(3.303e+23, 2.4397e6),
  venus(4.869e+24, 6.0518e6),
  earth(5.976e+24, 6.37814e6);

  final double mass;   // кг
  final double radius; // м

  const Planet(this.mass, this.radius);

  // Гравитация
  double get surfaceGravity => 6.67300E-11 * mass / (radius * radius);
}

print(Planet.earth.mass);             // 5.976e+24
print(Planet.earth.surfaceGravity);   // ~9.8
```

### Сравнение:
```python
# Python — Enum из модуля enum
from enum import Enum
class Color(Enum):
    RED = 1
    GREEN = 2
    BLUE = 3

# Python 3.11+ StrEnum
```

```cpp
// C++ — enum class (scoped enum)
enum class Color { Red, Green, Blue };
```

### Паттерн matching с enum:
```dart
switch (color) {
  case Color.red: print('Красный');
  case Color.green: print('Зелёный');
  case Color.blue: print('Синий');
}
// Exhaustive checking — компилятор проверит что все варианты обработаны
```

### Когда использовать:
- Статусы (Status.pending, Status.active, Status.closed)
- Типы (UserRole.admin, UserRole.guest)
- Режимы (Theme.light, Theme.dark)

(Чернышев, глава о enum; Dart By Example)
