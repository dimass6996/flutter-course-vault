---
tags: [flutter, dart, vm, движок, internals]
source_book: "Flutter in Action - Eric Windmill; Быстрый старт Flutter - А. Алеев"
difficulty: "эксперт"
created: 2026-05-29
---

# Dart VM Internals

## Архитектура Dart VM

Dart VM — это исполнительная среда, встроенная в Flutter Engine. Ключевые компоненты:

### Компоненты
1. **Dart Runtime** — система исполнения кода
2. **Garbage Collector (GC)** — автоматическая сборка мусора (аналог Java/Go GC)
3. **JIT Compiler** — для debug-режима и Hot Reload
4. **AOT Compiler** — для release-режима

### Snapshot-ы
- **Kernel Binary** (`.dill`) — промежуточное представление кода
- **App Snapshot** — состояние приложения для быстрого запуска
- **Full Snapshot** — включает стандартные библиотеки

## Garbage Collection

> В Dart, как и в Java и C#, присутствует garbage collector

- Все объекты наследуются от `Object`
- GC автоматически освобождает память
- В отличие от C++, нет ручного управления памятью (`new`/`delete`)
- В отличие от Python, GC более эффективен для мобильных приложений

## Event Loop

Dart использует **однопоточный event loop** (аналог JavaScript):
- **Microtask queue** — приоритетная очередь (синхронные задачи)
- **Event queue** — обычная очередь (I/O, таймеры, Future)

```dart
// Future ставит работу в Event queue
Future(() => print('event queue'));
// scheduleMicrotask ставит в Microtask queue
scheduleMicrotask(() => print('microtask queue'));
```

## Isolate

- Каждый isolate имеет **собственную память** и **event loop**
- Нет разделяемой памяти между isolate-ами
- Взаимодействие через **message passing** (аналог Go goroutines с каналами)
- Flutter Engine использует несколько isolate-ов

## Сравнение с C++/Python

| Аспект | Dart | C++ | Python |
|--------|------|-----|--------|
| Сборка мусора | Да (GC) | Нет (manual) | Да (GC) |
| Потоки | Isolate | std::thread | GIL |
| Типизация | Статическая | Статическая | Динамическая |
| JIT | Да | Нет | Да (CPython) |
| AOT | Да | Да | Ограниченно |

## Источники
- *Flutter in Action*, гл. 1 §1.1 "Why does Flutter use Dart?"
- *Быстрый старт Flutter*, Урок 2 "Компиляция"

## См. также
- [[Dart JIT vs AOT]]
- [[Flutter Architecture - Three Trees]]
- [[Streams и RxDart]]
