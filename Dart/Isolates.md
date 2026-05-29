---
tags: [dart, concurrency, parallelism]
source_book: "Чернышев - Основы Dart / Flutter in Action"
difficulty: "продвинутый"
---

# Isolates в Dart

## Что это и зачем

**Isolate** — это отдельная единица выполнения со **своей собственной памятью**. В отличие от потоков (threads), isolates **не разделяют память**.

### Сравнение с Python:

| Python | Dart |
|--------|------|
| `threading.Thread` | Нет аналога (нет threads) |
| `multiprocessing.Process` | `Isolate` |
| GIL блокирует параллелизм | Нет GIL, каждый isolate = отдельный поток |
| `Queue` для обмена | `SendPort` / `ReceivePort` |
| `pickle` для сериализации | Сообщения должны быть сериализуемыми |

### Как работает:
```dart
// Создание isolate
final receivePort = ReceivePort();
await Isolate.spawn(isolateFunction, receivePort.sendPort);

// Обмен сообщениями (не общая память!)
receivePort.listen((message) {
  print('Получено: $message');
});

// Функция для isolate
void isolateFunction(SendPort sendPort) {
  sendPort.send('Приват из isolate!');
}
```

### Compute — упрощённый вариант:
```dart
// Для одноразовых тяжёлых вычислений
final result = await compute(heavyFunction, inputData);
```

### Когда использовать:
- Тяжёлые вычисления (парсинг, шифрование, ML inference)
- Не блокировать UI thread (main isolate)
- Обработка изображений/видео

### Под капотом:
Каждый isolate имеет свой собственный **Event Loop** и **стек вызовов**. Обмен данными происходит через **message passing** (как в Erlang/Akka). Это безопаснее, чем shared memory — нет race conditions.

(Чернышев, глава об изолятах; Flutter in Action, глава о concurrency)
