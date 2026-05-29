---
tags: [flutter, dart, errors, exceptions, testing]
source_book: "Flutter in Action - Eric Windmill; Быстрый старт Flutter - А. Алеев; Beginning Flutter - Marco Napoli"
difficulty: "продвинутый"
created: 2026-05-29
---

# Error Handling Patterns

## Исключения в Dart

> Все исключения в Dart **unchecked**. Все исключения происходят в Runtime. Функция не обязана объявлять об исключении в сигнатуре. — *А. Алеев*

### try-catch-on

```dart
try {
  final response = await http.get(uri);
  final data = jsonDecode(response.body);
} on SocketException catch (e) {
  print('Нет интернета: $e');
} on HttpException catch (e) {
  print('HTTP ошибка: $e');
} on FormatException catch (e) {
  print('Ошибка формата: $e');
} catch (e) {
  print('Неизвестная ошибка: $e');
} finally {
  // Всегда выполняется
}
```

### Кастомные исключения

```dart
class ApiException implements Exception {
  final String message;
  final int? statusCode;
  
  ApiException(this.message, {this.statusCode});
  
  @override
  String toString() => 'ApiException: $message (code: $statusCode)';
}
```

## Error Handling в асинхронном коде

### Future с catchError

```dart
fetchData()
  .then((data) => processData(data))
  .catchError((error) => handleError(error));
```

### async/await с try-catch

```dart
Future<Data> loadData() async {
  try {
    final response = await http.get(url);
    return Data.fromJson(jsonDecode(response.body));
  } catch (e) {
    throw ApiException('Failed to load data');
  }
}
```

### Stream error handling

```dart
stream.listen(
  (data) => handleData(data),
  onError: (error) => handleError(error),
  cancelOnError: true, // Остановить стрим при ошибке
);
```

## ErrorWidget

Flutter показывает красный экран ошибки в debug-режиме. Для кастомизации:

```dart
ErrorWidget.builder = (FlutterErrorDetails details) {
  return Scaffold(
    body: Center(child: Text('Something went wrong')),
  );
};
```

## FlutterError и FlutterErrorDetails

```dart
FlutterError.onError = (FlutterErrorDetails details) {
  // Логирование ошибок
  FlutterError.presentError(details);
  // Отправка в Crashlytics
  FirebaseCrashlytics.instance.recordFlutterError(details);
};
```

## try-catch в BLoC

```dart
class WeatherBloc extends Bloc<WeatherEvent, WeatherState> {
  @override
  Stream<WeatherState> mapEventToState(WeatherEvent event) async* {
    if (event is FetchWeather) {
      yield WeatherLoading();
      try {
        final weather = await repository.getWeather(event.city);
        yield WeatherLoaded(weather);
      } catch (e) {
        yield WeatherError(e.toString());
      }
    }
  }
}
```

## Сравнение с C++/Python

| Концепция | Dart | C++ | Python |
|-----------|------|-----|--------|
| Исключения | `throw` / `try-catch` | `throw` / `try-catch` | `raise` / `try-except` |
| Тип | Unchecked | Checked/Unchecked | Unchecked |
| finally | Да | Да | Да |
| Stack trace | `StackTrace` | `std::stacktrace` (C++23) | `traceback` |
| Null safety | `?` / `!` / `??` | `std::optional` | `Optional` (typing) |

## Null Safety в Dart

```dart
// Nullable
String? name;

// Non-null assertion
String upperName = name!.toUpperCase();

// Null-aware operator
String displayName = name ?? 'Unknown';

// Conditional call
int? length = name?.length;

// Null-aware assignment
name ??= 'Default';
```

## Источники
- *Flutter in Action*, гл. 9 §9.1 "Catching errors with futures"
- *Быстрый старт Flutter*, Урок 2 "Исключения"
- *Beginning Flutter*, гл. 13 "Saving Data with Local Persistence"

## См. также
- [[BLoC Pattern]]
- [[HTTP и Dio Networking]]
- [[Streams и RxDart]]
