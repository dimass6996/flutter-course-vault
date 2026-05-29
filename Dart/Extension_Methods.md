---
tags: [dart, oop, extensions]
source_book: "Чернышев - Основы Dart / Flutter na praktike"
difficulty: "продвинутый"
---

# Extension Methods в Dart

## Что это

Extension methods позволяют **добавить методы к существующим классам** без модификации их кода. Придумано в C# (LINQ), адаптировано в Dart.

### Сравнение:
```python
# Python — monkey patching (опасно!)
str.capitalize_first = lambda self: self[0].upper() + self[1:]
```

```dart
// Dart — типобезопасно, проверяется компилятором
extension StringExtensions on String {
  String get capitalizeFirst => 
    '${this[0].toUpperCase()}${substring(1)}';
    
  List<String> chunk(int size) {
    return [substring(0, size), substring(size)];
  }
}

// Использование — как обычный метод
print('hello'.capitalizeFirst); // Hello
```

### Важные детали:
- **Статический** диспатч — разрешается в compile time
- Не модифицирует оригинальный класс (синтаксический сахар)
- Можно расширять даже `int`, `String`, `List` — встроенные типы
- **Не работает** с `dynamic` — нужен известный тип

### Когда использовать в Flutter:
```dart
extension BuildContextExtensions on BuildContext {
  ThemeData get theme => Theme.of(this);
  MediaQueryData get mediaQuery => MediaQuery.of(this);
  NavigatorState get navigator => Navigator.of(this);
}

// Вместо Theme.of(context).textTheme.headline6
// context.theme.textTheme.headline6
```

(Чернышев, глава об extension methods; Flutter na praktike)
