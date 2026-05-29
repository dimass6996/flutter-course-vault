---
tags: [flutter, navigation, routing, navigator, routes]
source_book: "Practical Flutter (Frank Zammetti)"
difficulty: "продвинутый"
---

# Navigation and Routing

## Navigator — стек навигации

`Navigator` — это **стек**, управляющий маршрутами в приложении. При создании `MaterialApp` автоматически создаётся Navigator.

### Базовые операции

```dart
// Переход на новый экран
Navigator.push(context, MaterialPageRoute<void>(
  builder: (context) => NewScreen()
));

// Возврат
Navigator.pop(context);

// Именованные маршруты
Navigator.pushNamed(context, "/birthdays");
```

### Определение маршрутов

```dart
MaterialApp(
  routes: <String, WidgetBuilder>{
    "/birthdays": (context) => Birthdays(),
    "/contacts": (context) => Contacts(),
  }
)
```

## Типы навигации

### Stack Navigation
- Классический стек: push/pop
- Можно получить результат после закрытия экрана

### Drawer Navigation
- Боковое меню (`Drawer` виджет)
- Выдвигается сбоку

### Tab Navigation
- `TabController` + `TabBar` + `TabBarView`
- Можно размещать вверху или внизу

### Dialog Navigation
- `showDialog()` + `AlertDialog`
- Модальные окна

## Вложенные Navigator-ы

Маршрут Navigator может иметь **дочерний Navigator**. Это позволяет реализовать независимые области навигации (например, tab-based навигация с собственной историей в каждой вкладке).

## Когда Navigator не лучший выбор

- Для простых переключений между табами — используйте `TabBar`
- Для drawer-навигации — `Drawer`
- Сложные сценарии могут потребовать кастомного подхода

## Возврат результата

```dart
// Отправка результата
Navigator.pop(context, "result_value");

// Получение результата
var result = await Navigator.push(context, MaterialPageRoute(...));
```

## Сравнение с C++/Python

- `Navigator` ≈ стек вызовов (call stack) — push добавляет, pop удаляет
- Именованные маршруты ≈ routing table в веб-фреймворках (Flask, Django)
- Вложенные навигаторы ≈ iframe в web или дочерние state machines

## Связанные концепции

- [[Widget_Lifecycle]]
- [[State_Management_Approaches]]

## Источники

- *Practical Flutter*, Frank Zammetti, Глава 3: «Navigation»
- *Beginning App Development with Flutter*, Rap Payne, Глава 7: «Navigation and Routing»
