---
tags: [dart, streams, reactive, async]
source_book: "Flutter in Action - Eric Windmill; Быстрый старт Flutter - А. Алеев"
difficulty: "продвинутый"
created: 2026-05-29
---

# Streams и RxDart

## Streams в Dart

Streams — это **последовательности асинхронных событий** (от 0 до n). Это реактивное программирование из коробки.

> Если вы знакомы с RxJava, то вам все должно быть понятно. Потоки — это Iterable асинхронных событий. — *А. Алеев*

## Типы Stream

### Single-subscription Stream
- По умолчанию на Stream может подписаться **только один слушатель**
- Аналог: `Future`, но для множества значений

### Broadcast Stream
- Для множества подписчиков: `stream.asBroadcastStream()`
- Позволяет нескольким виджетам слушать один поток

## StreamController

Для создания Stream вручную:
```dart
final controller = StreamController<int>();

// Отправка данных
controller.sink.add(1);
controller.sink.add(2);

// Получение данных
controller.stream.listen((data) => print(data));

// Обязательно закрыть!
controller.close();
```

## Подписка на Stream

```dart
stream.listen(
  (data) => print(data),          // данные
  onError: (error) => print(error), // ошибка
  onDone: () => print('done'),      // завершение
  cancelOnError: true,              // отмена при ошибке
);
```

> Есть флаг `cancelOnError`, который позволяет приложению не падать в случае ошибки в потоке — не нужно писать `onErrorReturn` как в RxJava. — *А. Алеев*

## Операторы Stream

- `map` — трансформация элементов
- `where` — фильтрация
- `expand` — раскрытие вложенных потоков
- `take` / `skip` — ограничение количества

## StreamBuilder

Виджет для использования Stream в UI:
```dart
StreamBuilder<int>(
  stream: bloc.counterStream,
  builder: (context, AsyncSnapshot<int> snapshot) {
    if (snapshot.hasData) {
      return Text('${snapshot.data}');
    }
    return CircularProgressIndicator();
  },
)
```

`AsyncSnapshot` — иммутабельное представление асинхронного вычисления.

## Async / Await

```dart
Future<String> fetchData() async {
  final response = await http.get(url);
  return response.body;
}
```

## Future vs Stream

| | Future | Stream |
|---|--------|--------|
| Значений | Одно | Несколько |
| Аналог | Promise | Observable (Rx) |
| Использование | HTTP запрос | WebSocket, BLoC |

## Сравнение с Python asyncio

| Концепция | Dart | Python |
|-----------|------|--------|
| Одно значение | `Future<T>` | `asyncio.Future` |
| Несколько значений | `Stream<T>` | `asyncio.Queue` / async generator |
| Ожидание | `await` | `await` |
| Создание потока | `StreamController` | `yield` в async def |
| Event loop | Встроен | `asyncio.run()` |

## Источники
- *Flutter in Action*, гл. 9 §9.2 "Sinks and streams"
- *Быстрый старт Flutter*, Урок 9 "Streams"

## См. также
- [[BLoC Pattern]]
- [[Reactive Programming Flutter]]
- [[Dart VM Internals]]
