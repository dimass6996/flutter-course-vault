---
tags: [dart, patterns, language]
source_book: "Чернышев - Основы Dart 3"
difficulty: "продвинутый"
---

# Pattern Matching в Dart 3

## Нововведение Dart 3

Pattern matching — мощный инструмент для деструктуризации и проверки данных. Аналог: `match` в Rust, `switch` с pattern в C++ (C++20 proposals), распаковка в Python.

### Типы паттернов:

#### 1. Constant Pattern:
```dart
switch (command) {
  case 'quit': exit(0);
  case 'help': showHelp();
  default: unknown();
}
```

#### 2. Variable Pattern (деструктуризация):
```dart
var (x, y) = (1, 2); // Record destructuring
switch (user) {
  case (var name, var age): print('$name, $age');
}
```

#### 3. Wildcard Pattern (_):
```dart
switch (point) {
  case (0, 0): print('origin');
  case (_, 0): print('on x-axis');
  case (0, _): print('on y-axis');
}
```

#### 4. Guard clause (when):
```dart
switch (shape) {
  case Circle(radius: var r) when r > 10: print('Big circle');
  case Circle(): print('Small circle');
}
```

#### 5. Null-check / Null-assert:
```dart
switch (maybeString) {
  case var s?: print('not null: $s');
  case null: print('is null');
}
```

### Сравнение с Python:
```python
# Python 3.10+ match/case
match command:
    case 'quit': exit(0)
    case (x, y): print(f'{x}, {y}')
```

Dart 3 pattern matching более мощный: есть guard clauses, exhaustive checking, и работает с Records.

(Чернышев, глава о паттернах)
