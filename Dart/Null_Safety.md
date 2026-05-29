---
tags: [dart, null-safety, type-system]
source_book: "Chernyshev - Основы Dart 2021"
difficulty: "продвинутый"
---

# Null Safety в Dart

## Проблема null

Основная проблема `null` — падение программы при вызове метода у переменной, ссылающейся на null. Null ничего не знает о поведении объекта. В C++ это segfault, в Python — `AttributeError: 'NoneType' object has no attribute ...`.

(Chernyshev, глава 1.6)

## Sound Null Safety (Dart 2.12+)

Начиная с Dart 2.12, **все** переменные по умолчанию **не могут** хранить `null`:

```dart
Cat myCat;
myCat.helloMaster(); // Ошибка: переменная не инициализирована

Cat myCat = null;    // Ошибка: нельзя присвоить null
```

Это **compile-time** проверка, а не runtime. В отличие от Python, где `Optional` — это просто аннотация типа (не запрещает null на этапе компиляции).

## Nullable типы — оператор `?`

Чтобы переменная могла хранить `null`, используется суффикс `?`:

```dart
Cat? myCat = null;  // OK
int? a;
String? name = null;
```

## Операторы для работы с null

### `?.` — условный вызов
Вызывает метод **только если** переменная не null:
```dart
cat?.helloMaster();  // Ничего не произойдёт, если cat == null
```

Аналог: `std::optional::value_or()` в C++17, `if obj is not None:` в Python.

### `??` — значение по умолчанию (null-coalescing)
```dart
final someCat = cat ?? Cat();  // Если cat == null, создаётся новый Cat
```

Аналог: `std::optional::value_or()` в C++23, `cat or Cat()` в Python.

### `!` — утверждение "не null"
Говорит компилятору: "я уверен, что значение не null". Если всё же null — **runtime исключение**:
```dart
cat!.helloMaster();  // _CastError, если cat == null
```

## Присваивание nullable → non-nullable

Нельзя напрямую присвоить nullable значение non-nullable переменной:
```dart
Cat? cat;
Cat newCat = cat;  // Ошибка: 'Cat?' не может быть 'Cat'
```

Но если компилятор может доказать, что значение не null:
```dart
Cat? cat = Cat();
Cat newCat = cat;  // OK, но с предупреждением
```

## Зачем это нужно

1. **Оптимизация компилятора** — меньше null-проверок → меньше кода → выше скорость
2. **Меньше ошибок** — NullPointerException/segfault на этапе компиляции
3. **Явный контракт** — видно, где значение может отсутствовать

## Связанные понятия

- [[Типы_данных_Dart]] — основы системы типов
- [[Final_Const_Late]] — `late` и null safety
- [[Future_API_Dart]] — Future тоже может быть nullable
