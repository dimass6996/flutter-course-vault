---
tags: [flutter, inheritedwidget, state_management, provider]
source_book: "Flutter in Action - Eric Windmill; Быстрый старт Flutter - А. Алеев; Beginning Flutter - Marco Napoli"
difficulty: "продвинутый"
created: 2026-05-29
---

# InheritedWidget и State Management

## InheritedWidget

Специальный виджет для передачи данных вниз по дереву виджетов без явного прокидывания через конструкторы.

### Создание

```dart
class AppState extends InheritedWidget {
  final int counter;
  final VoidCallback increment;
  
  const AppState({
    required this.counter,
    required this.increment,
    required Widget child,
  }) : super(child: child);
  
  static AppState of(BuildContext context) {
    return context.dependOnInheritedWidgetOfExactType<AppState>()!;
  }
  
  @override
  bool updateShouldNotify(AppState oldWidget) {
    return counter != oldWidget.counter;
  }
}
```

### Обёртка StatefulWidget

InheritedWidget иммутабелен, поэтому обновляется через StatefulWidget-обёртку:

```dart
class AppStateWidget extends StatefulWidget {
  final Widget child;
  const AppStateWidget({required this.child});
  
  @override
  _AppStateWidgetState createState() => _AppStateWidgetState();
}

class _AppStateWidgetState extends State<AppStateWidget> {
  int _counter = 0;
  
  void _increment() => setState(() => _counter++);
  
  @override
  Widget build(BuildContext context) {
    return AppState(
      counter: _counter,
      increment: _increment,
      child: widget.child,
    );
  }
}
```

### Использование

```dart
// В корне приложения
AppStateWidget(child: MyApp())

// В любом дочернем виджете
final state = AppState.of(context);
Text('${state.counter}');
ElevatedButton(onPressed: state.increment, child: Text('+'))
```

## Элементы и уведомления

> InheritedWidget содержит список ссылок на все зависящие от него виджеты. При пересоздании он уведомляет все виджеты через `didChangeDependencies()`. — *А. Алеев*

Механизм:
1. `InheritedElement` вызывает `notifyDependent()`
2. `notifyDependent()` вызывает на виджете `didChangeDependencies()`
3. Виджет перестраивается

## didChangeDependencies

```dart
@override
void didChangeDependencies() {
  super.didChangeDependencies();
  // Вызывается при изменении зависимых InheritedWidget
  final appState = AppState.of(context);
  _updateFromState(appState);
}
```

## Provider (на основе InheritedWidget)

Provider — обёртка над InheritedWidget для удобного использования:

```dart
// Создание
ChangeNotifierProvider(
  create: (_) => CounterModel(),
  child: MyApp(),
)

// Использование
Consumer<CounterModel>(
  builder: (context, model, child) => Text('${model.count}'),
)

// Чтение без перестройки
final model = Provider.of<CounterModel>(context, listen: false);
```

## Сравнение подходов

| Подход | Простота | Производительность | Тестируемость |
|--------|----------|-------------------|---------------|
| setState | ★★★★★ | ★★★ | ★ |
| InheritedWidget | ★★★ | ★★★★ | ★★★ |
| Provider | ★★★★★ | ★★★★ | ★★★★ |
| BLoC | ★★★ | ★★★★★ | ★★★★★ |

## Сравнение с C++/Python

| Концепция | Flutter | C++/Qt | Python |
|-----------|---------|--------|--------|
| Передача данных | InheritedWidget | Signal/Slot | Dependency injection |
| Глобальное состояние | Provider | Singleton + signals | Flask.g / globals |
| Реактивность | rebuild при изменении | repaint при сигнале | callback |

## Источники
- *Flutter in Action*, гл. 8 §8.2 "Pure Flutter state management: The InheritedWidget"
- *Быстрый старт Flutter*, Урок 6 "Inherited Widgets, Elements, Keys"
- *Beginning Flutter*, гл. 15 "Implementing the InheritedWidget"

## См. также
- [[BLoC Pattern]]
- [[Reactive Programming Flutter]]
- [[Dependency Injection]]
- [[Widget Lifecycle]]
