---
tags: [flutter, performance, optimization, rendering, const, repaint]
source_book: "Practical Flutter (Frank Zammetti)"
difficulty: "эксперт"
---

# Performance Optimization Flutter

## Ключевые принципы производительности

### 1. Flutter рендерит ВСЁ сам

Flutter **не использует нативные компоненты** платформы. Всё рисуется через Skia (C++ библиотека). Это даёт:
- Консистентный вид на всех платформах
- Нативную производительность (AOT компиляция)
- Полный контроль над отрисовкой

### 2. AOT vs JIT компиляция

| Режим | Описание |
|-------|----------|
| **AOT** (Ahead-of-Time) | Компиляция в нативный код (ARM/x86) для production. Максимальная производительность |
| **JIT** (Just-in-Time) | Используется в debug-режиме для hot reload. Медленнее, но удобнее для разработки |

### 3. const конструкторы

Используйте `const` конструкторы виджетов везде, где возможно:

```dart
// Плохо — виджет пересоздаётся каждый раз
Text('Hello')

// Хорошо — виджет создаётся один раз
const Text('Hello')
```

При `const` конструкторе Flutter может **сравнивать по ссылке** и пропускать перестроение.

### 4. shouldRepaint в CustomPainter

Метод `shouldRepaint()` **критичен** для производительности:

```dart
@override
bool shouldRepaint(CustomPainter oldDelegate) {
  // Возвращайте true ТОЛЬКО если данные изменились
  return oldDelegate.data != this.data;
}
```

### 5. RepaintBoundary

Изолируйте части UI, которые перерисовываются часто:

```dart
RepaintBoundary(
  child: MyFrequentlyUpdatingWidget(),
)
```

### 6. Preloading ресурсов

Для игр и анимаций — загружайте ресурсы **один раз**:

```dart
// Загрузка кадров спрайта один раз при инициализации
// вместо загрузки при каждом кадре
```

Flutter может быть достаточно умным, чтобы кешировать, но лучше не надеяться.

### 7. Оптимизация списков

- Используйте `ListView.builder()` для ленивой загрузки
- Не создавайте все элементы сразу
- Используйте `const` для элементов списка

## Hot Reload vs Hot Restart

| Операция | Что делает | Скорость |
|----------|-----------|----------|
| **Hot Reload** | Применяет изменения без перезапуска. Сохраняет состояние | < 1 сек |
| **Hot Restart** | Перезапускает приложение. Сбрасывает состояние | Несколько секунд |

Hot Reload работает через **JIT компиляцию** — обновляется только изменённый код.

## Dart Observatory

Инструмент для профилирования:
- Просмотр использования памяти
- Анализ производительности CPU
- Мониторинг потоков

## Flutter DevTools

- **Timeline** — визуализация рендеринга
- **Memory** — анализ использования памяти
- **Performance** — профилирование
- **Network** — сетевые запросы

## Сравнение с C++/Python

- AOT ≈ компиляция C++ в машинный код (максимальная скорость)
- JIT ≈ Python bytecode (интерпретация, удобно для dev)
- `const` виджеты ≈ `constexpr` в C++ (вычисление в compile-time)
- `RepaintBoundary` ≈ dirty region optimization в графических системах
- `ListView.builder()` ≈ virtual scrolling (как в React/Qt)

## Связанные концепции

- [[Flutter_Rendering_Pipeline]]
- [[CustomPainter_Canvas]]
- [[Widget_Lifecycle]]

## Источники

- *Practical Flutter*, Frank Zammetti, Глава 1: «Hot Reload», Глава 9: «FlutterHero game» (оптимизация игрового цикла)
- *Flutter Recipes*, Fu Cheng, Глава 2: «Dart Observatory», «Tracing Running Flutter Apps»
