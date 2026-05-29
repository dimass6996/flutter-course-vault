---
tags: [flutter, state, management, setState, provider, bloc, redux, scoped_model]
source_book: "Practical Flutter (Frank Zammetti)"
difficulty: "продвинутый"
---

# State Management Approaches

## Типы состояния в Flutter

### Локальное состояние (Local State)
- Управляется через `StatefulWidget` и `setState()`
- Существует в пределах одного виджета
- Простой подход: вызов `setState()` помечает виджет как dirty и вызывает перестроение

```dart
setState(() {
  _counter++;
});
```

### Глобальное состояние (Global State)
- Данные, которые нужны **нескольким виджетам** одновременно
- Может выходить за пределы жизни одного виджета
- Примеры: данные пользователя, настройки приложения, состояние навигации

## Подходы к управлению состоянием

### setState()
Самый базовый подход:
- Удобно для простых случаев
- Проблема: **prop drilling** — передача данных через множество уровней вложенности
- Не подходит для сложных приложений

### scoped_model
Один из простых подходов:
1. Создать наследника класса `Model` — здесь логика и данные
2. Вызывать `notifyListeners()` для уведомления виджетов
3. Обернуть дерево в `ScopedModel<МояМодель>(child: ...)`
4. Использовать `ScopedModelDescendant<МояМодель>` для доступа к данным

```dart
// 1. Модель
class MyModel extends Model {
  int _count = 0;
  int get count => _count;
  void increment() { _count++; notifyListeners(); }
}

// 2. Обёртка
ScopedModel<MyModel>(model: myModel, child: ...)

// 3. Потребитель
ScopedModelDescendant<MyModel>(
  builder: (context, child, model) => Text('${model.count}')
)
```

### BLoC (Business Logic Component)
- Использует `Stream` и `StreamBuilder`
- Отделяет бизнес-логику от UI
- Похож на паттерн **Observer** из C++/Python

### Redux
- Однонаправленный поток данных (unidirectional data flow)
- Store → Action → Reducer → Store → UI
- Хорош для сложных приложений с множеством перекрёстных зависимостей

### Provider
- Современный подход, основанный на [[InheritedWidget_Dependency_Injection|InheritedWidget]]
- Проще BLoC и Redux
- Рекомендуется сообществом Flutter

### Hooks
- Вдохновлён React Hooks
- Позволяют переиспользовать логику состояния между виджетами

## Какой подход выбрать

Flutter на момент написания книг **не давал канонического ответа**. Выбор зависит от:
- Сложности проекта
- Количества перекрёстных зависимостей между состояниями
- Личных предпочтений команды

## Сравнение с C++/Python

- `setState()` ≈ прямое изменение переменной и вызов `update()` в GUI-фреймворке
- BLoC ≈ паттерн Observer/Signal-Slot (Qt в C++ или `blinker` в Python)
- Redux ≈ архитектура event sourcing (события → редьюсер → новое состояние)
- Provider ≈ DI-контейнер с реактивными зависимостями

## Связанные концепции

- [[InheritedWidget_Dependency_Injection]]
- [[Widget_Lifecycle]]
- [[Flutter_Rendering_Pipeline]]

## Источники

- *Practical Flutter*, Frank Zammetti, Глава 5: «FlutterBook, Part I» (секция «On State Management»)
- *Beginning App Development with Flutter*, Rap Payne, Глава 9: «Managing State»
