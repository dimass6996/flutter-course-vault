---
tags: [dart, async, concurrency]
source_book: "Чернышев - Основы Dart / Flutter in Action"
difficulty: "продвинутый"
---

# Event Loop в Dart

## Как это работает под капотом

В Dart **однопоточная модель** с event loop. Это ключевое отличие от Python, где есть threading и GIL.

```
┌─────────────────────────────┐
│         Event Loop          │
│                             │
│  ┌───────────┐  ┌─────────┐ │
│  │Microtask  │  │ Event   │ │
│  │ Queue     │  │ Queue   │ │
│  │           │  │         │ │
│  │ Future.   │  │ I/O     │ │
│  │ then()    │  │ Timer   │ │
│  │ scheduleMicrotask │ onClick │ │
│  └───────────┘  └─────────┘ │
└─────────────────────────────┘
```

### Два очереди:
1. **Microtask Queue** — приоритетная. Сюда попадают `Future.then()`, `scheduleMicrotask()`
2. **Event Queue** — обычная. Сюда попадают I/O, таймеры, события UI, `Future()` constructor

### Правило выполнения:
- Event Loop сначала **полностью** опустошает Microtask Queue
- Только потом берёт **один** Event из Event Queue
- Повторяет

### Сравнение с Python:
- Python `asyncio` — аналогичная модель (event loop + coroutine)
- Но в Python есть `threading` и `multiprocessing` для настоящей параллельности
- В Dart для параллельности — **Isolates** (отдельная память, как `multiprocessing`)

### Пример:
```dart
void main() {
  print('1: start');
  
  Future(() => print('2: event queue'));
  
  Future.microtask(() => print('3: microtask'));
  
  scheduleMicrotask(() => print('4: microtask'));
  
  print('5: synchronous');
}
// Вывод: 1, 5, 3, 4, 2
// Сначала синхронный код, потом microtasks, потом events
```

(Чернышев, глава об асинхронности; Flutter in Action, глава 2)
