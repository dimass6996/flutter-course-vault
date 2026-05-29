---
tags: [flutter, lifecycle, widget, state]
source_book: "Flutter in Action - Eric Windmill; Beginning Flutter - Marco Napoli"
difficulty: "продвинутый"
created: 2026-05-29
---

# App Lifecycle и Widget Lifecycle

## StatelessWidget Lifecycle

```
Constructor → build()
```

- Иммутабельный, не имеет состояния
- `build()` вызывается:
  1. При первом создании
  2. Когда родительский виджет меняется
  3. Когда `InheritedWidget` изменился

## StatefulWidget Lifecycle

```
createState() → initState() → didChangeDependencies() → build()
                              → didUpdateWidget()       → build()
                              → setState()              → build()
                              → deactivate() → dispose()
```

### Методы жизненного цикла

| Метод | Когда вызывается | Назначение |
|-------|-----------------|------------|
| `createState()` | Создание виджета | Создаёт State объект |
| `initState()` | Один раз при вставке в дерево | Инициализация (подписки, контроллеры) |
| `didChangeDependencies()` | После initState, при изменении InheritedWidget | Зависимости от контекста |
| `build()` | Каждый раз при перерисовке | Построение UI |
| `didUpdateWidget(oldWidget)` | Когда конфигурация виджета изменилась | Обновление ссылок |
| `setState(() {})` | При изменении состояния | Помечает элемент как dirty |
| `deactivate()` | При удалении из дерева | Временное удаление |
| `dispose()` | При окончательном удалении | Очистка ресурсов |

## Element Lifecycle

```
createElement() → mount() → update() → deactivate() → unmount()
```

1. **Created** — Element создан через `widget.createElement()`
2. **Active** — после `mount()`, элемент в дереве, видим на экране
3. **Updated** — `update()` вызывается при изменении состояния
4. **Inactive** — после `deactivateChild()`, не видим
5. **Defunct** — после `unmount()`, не может быть возвращён

> Создание элементов — дорогостоящая операция, поэтому они должны быть по возможности переиспользованы. Это достигается с помощью ключей (Keys). — *А. Алеев*

## App Lifecycle

```dart
class AppLifecycleObserver extends WidgetsBindingObserver {
  @override
  void didChangeAppLifecycleState(AppLifecycleState state) {
    switch (state) {
      case AppLifecycleState.resumed:
        // Приложение на переднем плане
        break;
      case AppLifecycleState.inactive:
        // Неактивно (например, звонок)
        break;
      case AppLifecycleState.paused:
        // Приложение свёрнуто
        break;
      case AppLifecycleState.detached:
        // Отсоединено от engine
        break;
    }
  }
}
```

## Типы состояний

### Ephemeral State (эфемерное)
- Область видимости одного виджета
- Примеры: текущий прогресс слайдбара, состояние checkbox
- Управляется через `setState()`

### App State (приложения)
- Глобальное состояние, доступное через [[InheritedWidget]]
- Примеры: данные пользователя, настройки, корзина
- Управляется через BLoC, Redux, Provider и т.д.

## Keys

- **LocalKey** — уникален среди siblings
- **GlobalKey** — уникален во всём приложении
- Используются для переиспользования State объектов

```dart
// GlobalKey для доступа к состоянию
final GlobalKey<FormState> _formKey = GlobalKey<FormState>();

// LocalKey для идентификации элементов списка
Dismissible(key: ValueKey(item.id), ...)
```

## Сравнение с C++/Python

| Концепция | Flutter | C++/Qt | Python |
|-----------|---------|--------|--------|
| Инициализация | `initState()` | constructor | `__init__()` |
| Очистка | `dispose()` | destructor | `__del__()` / context manager |
| Обновление UI | `setState()` → `build()` | `update()` → `repaint()` | callback |
| Жизненный цикл | Framework managed | Manual / RAII | GC managed |

## Источники
- *Flutter in Action*, гл. 3 §3.2 "Widgets: The widget tree", гл. 8 §8.1 "Deep dive into StatefulWidgets"
- *Beginning Flutter*, гл. 1 "Understanding Widget Lifecycle Events"
- *Быстрый старт Flutter*, Урок 6 "Elements"

## См. также
- [[Flutter Architecture - Three Trees]]
- [[BLoC Pattern]]
- [[InheritedWidget и State Management]]
