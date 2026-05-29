---
tags: [flutter, state_management, bloc, архитектура]
source_book: "Flutter in Action - Eric Windmill; Быстрый старт Flutter - А. Алеев; Beginning Flutter - Marco Napoli"
difficulty: "продвинутый"
created: 2026-05-29
---

# BLoC Pattern (Business Logic Component)

BLoC — это **компонент бизнес-логики**, инкапсулирующий слой бизнес-логики приложения.

## Архитектура

```
┌──────────┐     ┌──────────┐     ┌──────────┐
│  Events  │────▶│   BLoC   │────▶│  State   │
│  (Input) │     │ (Logic)  │     │ (Output) │
└──────────┘     └──────────┘     └──────────┘
                       ▲                │
                       │                ▼
                 ┌──────────┐     ┌──────────┐
                 │ Repository│     │ Widgets  │
                 └──────────┘     └──────────┘
```

## Ключевые компоненты

### 1. Events (События)
- Входные данные для BLoC
- Обычно наследуются от базового класса Event
- Примеры: `IncrementEvent`, `DecrementEvent`, `LoadWeatherEvent`

### 2. States (Состояния)
- Выходные данные, на которые подписывается UI
- Примеры: `LoadingState`, `LoadedState`, `ErrorState`

### 3. StreamController и Stream
BLoC работает через **реактивные потоки**:
- `StreamController` — обёртка для создания потока
- `sink.add(event)` — отправка события в BLoC
- `stream` — поток состояний для UI

## Реализация на чистых Streams

```dart
class CounterBloc {
  int _count = 0;
  final _counterController = StreamController<int>();
  final _counterEventController = StreamController<CounterEvent>();
  
  Stream<int> get counterStream => _counterController.stream;
  Sink<CounterEvent> get counterEventSink => _counterEventController.sink;
  
  CounterBloc() {
    _counterEventController.stream.listen(_mapEventToState);
  }
  
  void _mapEventToState(CounterEvent event) {
    if (event is Increment) _count++;
    if (event is Decrement) _count--;
    _counterController.sink.add(_count);
  }
  
  void dispose() {
    _counterController.close();
    _counterEventController.close();
  }
}
```

## BLoC Library (flutter_bloc)

### BlocProvider
Передаёт BLoC дереву виджетов через [[InheritedWidget]]:
```dart
BlocProvider(
  create: (context) => WeatherBloc(repository),
  child: WeatherPage(),
)
```

### MultiBlocProvider
Для нескольких BLoC-ов:
```dart
MultiBlocProvider(
  providers: [
    BlocProvider<WeatherBloc>(...),
    BlocProvider<PlacesBloc>(...),
  ],
  child: MyApp(),
)
```

### BlocBuilder
Подписывается на изменения состояния:
```dart
BlocBuilder<WeatherBloc, WeatherState>(
  builder: (context, state) {
    if (state is WeatherLoading) return CircularProgressIndicator();
    if (state is WeatherLoaded) return WeatherList(state.weather);
    ...
  },
)
```

## Практические рекомендации

> При проектировании архитектуры приложения на Flutter надо стремиться к тому, чтобы на каждый элемент бизнес-логики был свой отдельный BLoC. — *А. Алеев*

## Сравнение с MVVM
BLoC — это аналог **ViewModel** в MVVM: позволяет UI подписываться на изменения состояния через реактивные потоки.

## Сравнение с Python
- BLoC похож на паттерн **Observer** из Python (но с типизацией)
- StreamController аналогичен `asyncio.Queue` но с broadcast возможностями

## Источники
- *Flutter in Action*, гл. 8 §8.3 "Blocs: Business Logic Components"
- *Быстрый старт Flutter*, Урок 9 "BLoC, Streams"
- *Beginning Flutter*, гл. 15-16 "Implementing the BLoC Pattern"

## См. также
- [[Streams и RxDart]]
- [[Reactive Programming Flutter]]
- [[State Management Flutter]]
