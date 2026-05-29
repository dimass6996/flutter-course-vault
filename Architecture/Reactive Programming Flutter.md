---
tags: [flutter, reactive, streams, state_management, observer]
source_book: "Flutter in Action - Eric Windmill; Beginning Flutter - Marco Napoli"
difficulty: "продвинутый"
created: 2026-05-29
---

# Reactive Programming во Flutter

## Декларативный подход

Flutter — **декларативный** фреймворк. UI строится как функция от состояния:

```
UI = f(state)
```

> Поскольку Flutter декларативный, пользовательский интерфейс строится как некоторая функция от состояния. Если вы хотите изменить UI, Вам нужно обновить состояние. — *А. Алеев*

В отличие от **императивного** подхода (Android XML + `setText()`), во Flutter вы **описываете** что должно быть, а не как это сделать.

## Observer Pattern через Streams

Dart Streams реализуют паттерн **Observer**:

```
Observable (Stream) ──notify──▶ Observer (Listener)
```

```dart
// Создание observable
final controller = StreamController<int>();

// Подписка (observer)
controller.stream.listen((value) => print(value));

// Публикация события
controller.sink.add(42);
```

## StreamBuilder — реактивный виджет

```dart
StreamBuilder<List<Todo>>(
  stream: todoBloc.todosStream,
  builder: (context, AsyncSnapshot<List<Todo>> snapshot) {
    if (snapshot.connectionState == ConnectionState.waiting) {
      return CircularProgressIndicator();
    }
    if (snapshot.hasError) {
      return Text('Error: ${snapshot.error}');
    }
    return ListView.builder(
      itemCount: snapshot.data!.length,
      itemBuilder: (ctx, i) => TodoTile(snapshot.data![i]),
    );
  },
)
```

## FutureBuilder — для одноразовых данных

```dart
FutureBuilder<User>(
  future: api.getUser(id),
  builder: (context, snapshot) {
    if (snapshot.hasData) return Text(snapshot.data!.name);
    if (snapshot.hasError) return Text('Error');
    return CircularProgressIndicator();
  },
)
```

## Сравнение подходов к state management

| Подход | Reactive? | Сложность | Использование |
|--------|-----------|-----------|---------------|
| setState | Нет | Простой | Ephemeral state |
| InheritedWidget | Частично | Средний | App state |
| BLoC + Streams | Полностью | Средний-сложный | Production apps |
| Provider | Полностью | Простой | Рекомендуемый |
| Riverpod | Полностью | Средний | Современный стандарт |
| Redux | Полностью | Сложный | Сложные приложения |

## InheritedWidget как фундамент

> Theme.of(context).textTheme и MediaQuery.of(context).size — это уже использование InheritedWidget. — *А. Алеев*

InheritedWidget — основа всех state management решений. `of(context)` вызывает `BuildContext.inheritFromWidgetOfExactType()`.

## Рекомендации по выбору

1. **Простые виджеты** → `setState()`
2. **Локальное состояние нескольких виджетов** → `InheritedWidget` / Provider
3. **Сложная бизнес-логика** → BLoC
4. **Строгий контроль** → Redux
5. **Современный подход** → Riverpod

## Сравнение с C++/Python

| Концепция | Flutter | C++ | Python |
|-----------|---------|-----|--------|
| Observer | Streams | signals/slots (Qt) | asyncio, RxPY |
| Reactive UI | StreamBuilder | QML bindings | — |
| State management | BLoC/Provider | MVC/MVP | Flask state |
| Декларативный UI | Widget tree | QML | Jinja2 templates |

## Источники
- *Flutter in Action*, гл. 8 "Flutter state management"
- *Beginning Flutter*, гл. 15 "Adding State Management"
- *Быстрый старт Flutter*, Урок 9 "BLoC, Streams"

## См. также
- [[BLoC Pattern]]
- [[Streams и RxDart]]
- [[Dependency Injection]]
