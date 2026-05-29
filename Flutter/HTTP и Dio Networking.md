---
tags: [flutter, networking, http, dio, api]
source_book: "Flutter in Action - Eric Windmill; Быстрый старт Flutter - А. Алеев"
difficulty: "продвинутый"
created: 2026-05-29
---

# HTTP и сетевые запросы во Flutter

## Пакет http

Базовый пакет для HTTP-запросов:
```yaml
# pubspec.yaml
dependencies:
  http: <версия>
```

```dart
import 'package:http/http.dart';

// Простой GET
var response = await http.get(Uri.parse('https://api.example.com/data'));

// С параметрами
var uri = Uri.https('api.openweathermap.org', '/data/2.5/forecast', {
  'lat': '55.75',
  'lon': '37.62',
  'appid': API_KEY,
});
var response = await http.get(uri);
```

## Dio (продвинутый HTTP-клиент)

```yaml
dependencies:
  dio: ^5.0.0
```

### Преимущества над http пакетом:
- Interceptors (перехватчики запросов/ответов)
- Отмена запросов (CancelToken)
- Загрузка файлов с прогрессом
- Таймауты
- Retry логика

```dart
final dio = Dio(BaseOptions(
  baseUrl: 'https://api.example.com',
  connectTimeout: Duration(seconds: 5),
));

// GET
final response = await dio.get('/users', queryParameters: {'page': 1});

// POST
final response = await dio.post('/users', data: {'name': 'Test'});

// Interceptor
dio.interceptors.add(InterceptorsWrapper(
  onRequest: (options, handler) {
    options.headers['Authorization'] = 'Bearer $token';
    handler.next(options);
  },
  onError: (error, handler) {
    // Обработка ошибок
    handler.next(error);
  },
));
```

## Обработка ошибок

```dart
try {
  final response = await http.get(uri);
  if (response.statusCode == 200) {
    return jsonDecode(response.body);
  } else {
    throw Exception('Failed to load: ${response.statusCode}');
  }
} catch (e) {
  // Обработка ошибки
}
```

## FutureBuilder для UI

```dart
FutureBuilder<WeatherData>(
  future: weatherRepository.getWeather(lat, lon),
  builder: (context, snapshot) {
    if (snapshot.connectionState == ConnectionState.waiting) {
      return CircularProgressIndicator();
    }
    if (snapshot.hasError) {
      return Text('Error: ${snapshot.error}');
    }
    return WeatherWidget(snapshot.data!);
  },
)
```

## RefreshIndicator (Pull-to-Refresh)

```dart
RefreshIndicator(
  onRefresh: () async {
    final completer = Completer<void>();
    // Запускаем обновление
    bloc.add(RefreshEvent());
    // Ждём завершения
    return completer.future;
  },
  child: ListView(...),
)
```

## Сравнение с Python

| Концепция | Flutter/Dart | Python |
|-----------|-------------|--------|
| HTTP клиент | `http` / `dio` | `requests` / `httpx` |
| Асинхронный | `Future<Response>` | `async` + `aiohttp` |
| JSON decode | `jsonDecode()` | `json.loads()` |
| Interceptors | Dio interceptors | middleware |

## Источники
- *Flutter in Action*, гл. 10 §10.1 "HTTP and Flutter"
- *Быстрый старт Flutter*, Урок 5 "Загрузка данных с сервера"

## См. также
- [[JSON Serialization]]
- [[Streams и RxDart]]
- [[Error Handling Patterns]]
