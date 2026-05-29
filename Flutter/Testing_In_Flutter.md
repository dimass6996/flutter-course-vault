---
tags: [flutter, testing, unit-test, widget-test, integration-test, flutter-driver]
source_book: "Flutter Recipes (Fu Cheng)"
difficulty: "продвинутый"
---

# Testing in Flutter

## Три уровня тестирования

### 1. Unit-тесты
Тестируют отдельные функции, методы, классы.
- Пакет: `flutter_test` (уже есть в `pubspec.yaml`)
- Не требуют запуска приложения
- Аналогия: `unittest` в Python, Google Test в C++

### 2. Widget-тесты
Тестируют отдельные виджеты и их поведение.
- Используют `testWidgets()` вместо `test()`
- Создают виджет в тестовом окружении
- Могут эмулировать нажатия, ввод текста и т.д.

```dart
import 'package:flutter_test/flutter_test.dart';

testWidgets('Counter increments', (WidgetTester tester) async {
  await tester.pumpWidget(MyApp());
  expect(find.text('0'), findsOneWidget);
  await tester.tap(find.byIcon(Icons.add));
  await tester.pump();
  expect(find.text('1'), findsOneWidget);
});
```

### 3. Integration-тесты
Тестируют приложение **целиком** на устройстве/эмуляторе.
- Инструмент: **Flutter Driver**
- Тестовые скрипты запускаются на локальной машине
- Приложение работает в эмуляторе
- Можно эмулировать нажатия, скроллинг и проверять свойства виджетов

## Flutter Driver

```bash
# Запуск интеграционных тестов
flutter drive --target=test_driver/main.dart

# Подключение к запущенному приложению
flutter drive --use-existing-app=http://localhost:50124

# Сохранение приложения запущенным после тестов
flutter drive --keep-app-running
```

### Конвенции файлов
- Точка входа: `lib/main.dart`
- Тестовый скрипт: `test_driver/main_test.dart` (суффикс `_test.dart`)
- Можно указать явно: `--driver=test_driver/simple.dart`

## Другие инструменты

| Команда | Описание |
|---------|----------|
| `flutter test` | Запуск unit и widget тестов |
| `flutter drive` | Запуск интеграционных тестов |
| `flutter analyze` | Статический анализ кода |
| `flutter format` | Форматирование кода |

## Сравнение с C++/Python

- Unit-тесты ≈ `pytest` (Python), Google Test (C++)
- Widget-тесты ≈ Selenium (web) или snapshot-тесты
- Integration-тесты ≈ end-to-end тесты с Appium/Espresso
- Flutter Driver ≈ WebDriver protocol

## Связанные концепции

- [[Widget_Lifecycle]]
- [[Performance_Optimization_Flutter]]

## Источники

- *Flutter Recipes*, Fu Cheng, Глава 2, Рецепт 2-12: «Running Flutter Tests», Рецепт 2-22: «Running Integration Tests»
