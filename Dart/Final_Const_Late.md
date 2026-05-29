---
tags: [dart, final, const, late, modifiers]
source_book: "Chernyshev - Основы Dart 2021"
difficulty: "продвинутый"
---

# final, const и late в Dart

## final vs const

Оба модификатора делают переменную **неизменяемой**, но с принципиальной разницей:

| | `final` | `const` |
|---|---------|---------|
| **Когда инициализируется** | Runtime (один раз) | Compile-time (только константные выражения) |
| **Можно ли отложить инициализацию** | Да (только в теле функции/класса) | Нет |
| **Аналог в C++** | `const` с runtime-значением | `constexpr` |
| **Аналог в Python** | Нет прямого аналога | Нет прямого аналога |

(Chernyshev, глава 1.5)

## Примеры

```dart
final int a;      // OK, инициализация позже
const int b = 10; // OK, константа времени компиляции

a = 4;   // OK
a = 3;   // Ошибка: final можно установить только один раз
b = 5;   // Ошибка: const нельзя переприсвоить
```

## const — не только для переменных

`const` можно использовать для создания **неизменяемых значений** и **константных конструкторов**:

```dart
var first = const [];        // first может быть переприсвоен
final second = const [];     // second нельзя переприсвоить, список неизменяем
const third = [];            // то же самое, что const third = const []

first = const [10, 3, 23];   // OK (переприсваивание var)
first[0] = 30;               // Ошибка: Cannot modify an unmodifiable list
```

## Константные коллекции

```dart
var constList = const [4, 2, 1];
constList[0] = 5; // Ошибка: Cannot modify an unmodifiable list
```

**Важно:** в C++ `const std::vector<int>` запрещает модификацию, но не гарантирует глубокую неизменяемость содержимого (если элементы — указатели). В Dart `const` для коллекций делает **всё содержимое** неизменяемым.

## late — отложенная инициализация

Модификатор `late` (Dart 2.12+) используется в двух случаях:

### 1. Отложенная инициализация non-nullable переменной
```dart
late String name;  // Не null, но инициализация позже
// print(name);    // LateInitializationError!
name = 'Михаил';
print(name);       // OK
```

### 2. Ленивая инициализация (lazy initialization)
Переменная инициализируется **только при первом обращении**:
```dart
late final expensiveValue = computeExpensive();
// computeExpensive() не вызовётся, пока не обратимся к expensiveValue
```

Аналог: `lazy val` в Scala, `lazy` в Kotlin, `std::call_once` в C++.

## Отличие late от final

| | `final` | `late` |
|---|---------|--------|
| Можно объявить на верхнем уровне | Нет (только в теле) | Да |
| Обязательна инициализация до использования | Да (compile-time) | Нет (runtime ошибка) |
| Может быть non-nullable без инициализации | Нет | Да |

## Связанные понятия

- [[Null_Safety]] — `late` работает в связке с null safety
- [[Типы_данных_Dart]] — неизменяемые типы (String)
- [[StatefulWidget_Flutter]] — `late` часто используется для инициализации в `initState`
