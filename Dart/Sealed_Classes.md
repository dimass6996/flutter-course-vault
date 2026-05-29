---
tags: [dart, types, sealed, dart3]
source_book: "Чернышев - Основы Dart 3"
difficulty: "эксперт"
---

# Sealed Classes (Dart 3)

## Ограниченная иерархия типов

`sealed` class — это абстрактный класс, подтипы которого **известны компилятору на этапе компиляции**. Это enables exhaustive pattern matching.

### Синтаксис:
```dart
sealed class Shape {}

class Circle extends Shape {
  final double radius;
  Circle(this.radius);
}

class Square extends Shape {
  final double side;
  Square(this.side);
}

class Triangle extends Shape {
  final double base, height;
  Triangle(this.base, this.height);
}
```

### Exhaustive pattern matching:
```dart
double area(Shape shape) {
  return switch (shape) {
    Circle c => 3.14 * c.radius * c.radius,
    Square s => s.side * s.side,
    Triangle t => 0.5 * t.base * t.height,
    // Если убрать один вариант — ОШИБКА КОМПИЛЯЦИИ!
  };
}
```

### Сравнение:
```rust
// Rust — enum (алгебраический тип данных)
enum Shape {
    Circle(f64),
    Square(f64),
    Triangle { base: f64, height: f64 },
}
```

```kotlin
// Kotlin — sealed class
sealed class Shape
data class Circle(val radius: Double) : Shape()
data class Square(val side: Double) : Shape()
```

### Sealed vs Abstract:
- **abstract**: подтипы могут быть где угодно
- **sealed**: подтипы **только в том же файле** → компилятор знает все варианты
- exhaustive checking работает только с sealed

### Когда использовать:
- Состояния (Success, Error, Loading)
- События BLoC (LoginEvent, LogoutEvent)
- Вместо enum когда нужны разные поля у вариантов

(Чернышев, глава о sealed classes)
