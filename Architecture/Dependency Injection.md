---
tags: [flutter, di, dependency_injection, architecture, testing]
source_book: "Flutter in Action - Eric Windmill; Быстрый старт Flutter - А. Алеев; Beginning Flutter - Marco Napoli"
difficulty: "эксперт"
created: 2026-05-29
---

# Dependency Injection

## Зачем DI во Flutter

> Для того, чтобы протестировать отдельный участок приложения, необходимо чтобы объекты, от которых этот участок зависит, инстанциировались вовне. Так мы сможем подставлять замоканные зависимости. — *А. Алеев*

Принцип **Single Responsibility**: компонент должен отвечать за одно, а зависимости создаваться и предоставляться извне.

## InheritedWidget как Provider

`InheritedWidget` — нативный способ передачи данных вниз по дереву:

```dart
class MyProvider extends InheritedWidget {
  final MyService service;
  
  const MyProvider({
    required this.service,
    required Widget child,
  }) : super(child: child);
  
  static MyProvider of(BuildContext context) {
    return context.dependOnInheritedWidgetOfExactType<MyProvider>()!;
  }
  
  @override
  bool updateShouldNotify(MyProvider oldWidget) => service != oldWidget.service;
}
```

Использование:
```dart
// В корне приложения
MyProvider(
  service: MyService(),
  child: MyApp(),
)

// В любом дочернем виджете
final service = MyProvider.of(context).service;
```

## Injector пакет

Легковесный DI-контейнер:

```yaml
dependencies:
  injector: ^2.0.0
```

```dart
void main() {
  initInjector();
  runApp(MyApp());
}

void initInjector() {
  Injector.appInstance
    ..registerSingleton<WeatherRepository>((_) => WeatherRepositoryImpl())
    ..registerSingleton<PlacesRepository>((_) => PlacesRepositoryImpl())
    ..registerDependency<WeatherBloc>((injector) => WeatherBloc(
      repository: injector.get<WeatherRepository>(),
    ));
}

// Получение зависимости
final repo = Injector.appInstance.get<WeatherRepository>();
```

## get_it (популярный DI)

```yaml
dependencies:
  get_it: ^7.6.0
```

```dart
final getIt = GetIt.instance;

void setup() {
  getIt.registerSingleton<ApiClient>(ApiClient());
  getIt.registerFactory<WeatherBloc>(() => WeatherBloc(getIt<ApiClient>()));
}

// Использование
final bloc = getIt<WeatherBloc>();
```

## DI в BLoC через BlocProvider

```dart
// Регистрация
MultiBlocProvider(
  providers: [
    BlocProvider<AuthenticationBloc>(
      create: (context) => AuthenticationBloc(
        authService: getIt<AuthService>(),
      ),
    ),
    BlocProvider<HomeBloc>(
      create: (context) => HomeBloc(
        databaseService: getIt<DatabaseService>(),
      ),
    ),
  ],
  child: MyApp(),
)
```

## DI и тестирование

```dart
// В тестах заменяем зависимости на моки
class MockWeatherRepository extends Mock implements WeatherRepository {}

test('WeatherBloc emits loaded state', () {
  final mockRepo = MockWeatherRepository();
  when(mockRepo.getWeather(any)).thenAnswer((_) async => testWeather);
  
  final bloc = WeatherBloc(repository: mockRepo);
  bloc.add(FetchWeather('Moscow'));
  
  expectLater(bloc, emitsInOrder([
    WeatherLoading(),
    WeatherLoaded(testWeather),
  ]));
});
```

## Паттерны DI

| Паттерн | Описание | Flutter реализация |
|---------|----------|-------------------|
| Constructor injection | Через конструктор | BLoC конструкторы |
| Setter injection | Через сеттеры | Редко используется |
| Interface injection | Через интерфейс | Абстрактные классы репозиториев |

## Сравнение с C++/Python

| Концепция | Flutter/Dart | C++ | Python |
|-----------|-------------|-----|--------|
| DI контейнер | get_it, injector | Boost.DI, fruit | dependency-injector |
| Service locator | Injector | Service Locator | importlib |
| Моки для тестов | Mockito | Google Mock | unittest.mock |
| Singleton | registerSingleton | static instance | module-level |

## Источники
- *Быстрый старт Flutter*, Урок 10 "Dependency Injection во Flutter"
- *Beginning Flutter*, гл. 16 "Using dependency injection"
- *Flutter in Action*, гл. 10 §10.4 "Dependency injection"

## См. также
- [[BLoC Pattern]]
- [[Error Handling Patterns]]
