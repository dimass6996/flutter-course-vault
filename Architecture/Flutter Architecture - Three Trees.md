---
tags: [flutter, архитектура, движок, рендеринг]
source_book: "Flutter in Action - Eric Windmill; Beginning Flutter - Marco Napoli"
difficulty: "продвинутый"
created: 2026-05-29
---

# Архитектура Flutter: три дерева

Flutter использует **три дерева** для построения и отрисовки UI:

## 1. Widget Tree (Дерево виджетов)
- Содержит **конфигурации** (инструкции) для построения UI
- Виджеты — **иммутабельные** объекты, описывающие часть интерфейса
- Разработчик создаёт виджеты, вкладывая их друг в друга (композиция)

## 2. Element Tree (Дерево элементов)
- Каждый виджет создаёт соответствующий **Element** через `createElement()`
- Element — это виджет, **смонтированный** (rendered) на экране
- `BuildContext` — это на самом деле `Element` объект
- Element хранит ссылку на виджет и отвечает за сравнение изменений
- **Жизненный цикл Element**: `createElement` → `mount` → `update` → `deactivate` → `unmount`

## 3. Render Tree (Дерево рендеринга)
- Низкоуровневая система layout и painting
- Использует `RenderObject` для вычисления layout и протоколов отрисовки
- Разработчику обычно не нужно взаимодействовать напрямую

## Сравнение с C++/Python
В отличие от C++, где виджеты/элементы создаются явно и управляются вручную, в Flutter Framework сам управляет жизненным циклом Element-ов. Это похоже на виртуальный DOM в React, но вместо JavaScript bridge — прямая компиляция в native ARM код.

## Три уровня Flutter SDK
```
┌─────────────────────────┐
│      Framework (Dart)    │  ← Виджеты, Material, Cupertino
├─────────────────────────┤
│      Engine (C++)        │  ← Skia, Dart Runtime, Platform Channels
├─────────────────────────┤
│      Embedder (Platform) │  ← Surface, Threads, Event Loop
└─────────────────────────┘
```

## Источники
- *Flutter in Action*, гл. 1 §1.10 "Flutter rendering: Under the hood", гл. 3 §3.7 "The element tree"
- *Beginning Flutter*, гл. 1 "Understanding the Widget Tree and the Element Tree"

## См. также
- [[Widget Lifecycle]]
- [[Element Lifecycle]]
- [[Dart JIT vs AOT]]
