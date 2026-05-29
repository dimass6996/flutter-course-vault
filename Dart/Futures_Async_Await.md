---
tags: [dart, async, futures]
source_book: "Чернышев - Основы Dart / Dart By Example"
difficulty: "продвинутый"
---

# Futures и async/await в Dart

## Future — это обещание результата

`Future<T>` в Dart = `Promise` в JS = `Task` в C++ = `Future` в Python.

### Под капотом:
```dart
Future<String> fetchUser() async {
  // Помечает точку приостановки (suspension point)
  final response = await http.get('/user');
  // Функция приостанавливается, event loop свободен
  return response.body;
}
```

**Ключевое:** `await` **не блокирует** поток. Функция «замораживается» в этой точке, event loop продолжает обрабатывать другие события. Когда результат готов — выполнение возобновляется.

### Сравнение с Python:
```python
# Python
async def fetch_user():
    response = await aiohttp.get('/user')  # suspension point
    return response.text
```
Почти идентично! Но:
- В Dart `Future` — это объект, который можно передавать
- В Python `coroutine` нужно явно `await`ить

### Цепочки:
```dart
fetchUser()
  .then((user) => parseUser(user))  // microtask
  .then((parsed) => saveUser(parsed))
  .catchError((e) => handleError(e));
```

### async* — генератор потока:
```dart
Stream<int> countStream() async* {
  for (int i = 0; i < 10; i++) {
    await Future.delayed(Duration(seconds: 1));
    yield i;  // Как yield в Python generators
  }
}
```

### sync* — ленивый итератор:
```dart
Iterable<int> fibonacci() sync* {
  int a = 0, b = 1;
  while (true) {
    yield a;
    var temp = a;
    a = b;
    b = temp + b;
  }
}
```

(Чернышев, глава о Future; Dart By Example, глава об асинхронности)
