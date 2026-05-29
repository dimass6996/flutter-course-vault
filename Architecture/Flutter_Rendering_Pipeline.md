---
tags: [flutter, rendering, pipeline, архитектура, движок]
source_book: "Flutter Recipes (Fu Cheng)"
difficulty: "эксперт"
---

# Flutter Rendering Pipeline

## Как виджеты превращаются в пиксели

Flutter использует **трёхуровневую архитектруру деревьев** для рендеринга UI:

1. **Widget tree** — декларативное описание UI. Виджеты — это неизменяемые (immutable) конфигурации, описывающие часть пользовательского интерфейса. Все поля виджетов `final`.

2. **Element tree** — конкретные экземпляры (инстансы) виджетов в дереве. Процесс превращения Widget в Element называется **inflation** («раздувание»). Класс Widget имеет метод `createElement()`, который создаёт конкретный Element.

3. **Render tree** — дерево `RenderObject`-ов, которые вычисляют размеры и позиции элементов. Корень дерева — `RenderView`.

## Роль движка

Движок Flutter написан на **C++** и использует графическую библиотеку **Skia** (также написанную на C++) для рендеринга. Это даёт нативную производительность. Flutter **не использует нативные компоненты платформы** — кнопка рисуется самим Flutter, а не вызывается через API ОС.

> Аналогия для C++ разработчика: представьте, что у вас есть свой графический рендерер, который получает команды на отрисовку и транслирует их в вызовы OpenGL/Vulkan/Metal.

## Связь трёх деревьев

```
Widget (описание) 
  → Element (инстанс, жизненный цикл) 
    → RenderObject (размеры, позиция, отрисовка)
```

- Виджет может быть инстанцирован ноль или много раз
- Фреймворк управляет жизненным циклом Element-ов
- `RenderObject` определяет базовый layout-протокол через метод `layout(Constraints)`

## Layout-алгоритм

Layout выполняется **за один проход** по render tree:

1. **Фаза вниз**: передаются Constraints от родителя к детям
2. **Фаза вверх**: возвращаются конкретные размеры и смещения

Виджеты, использующие **tight constraints** (жёсткие ограничения, где min == max), не требуют перерасчёта layout — это оптимизация.

## Классы для layout

- `RenderObject` — базовый класс, определяет layout-протокол
- `RenderBox` — реализует 2D декартову систему координат (по умолчанию)
- `BoxConstraints` — ограничения: `minWidth`, `maxWidth`, `minHeight`, `maxHeight`
- `BoxParentData.offset` — смещение дочернего элемента в координатах родителя

## Связанные концепции

- [[Widget_vs_Element_vs_RenderObject]]
- [[BuildContext_Explained]]
- [[Performance_Optimization_Flutter]]
- [[CustomPainter_Canvas]]

## Источники

- *Flutter Recipes*, Fu Cheng, Глава 4: «Understanding Widgets», Глава 5: «Layout Widgets»
- *Practical Flutter*, Frank Zammetti, Глава 1: «Flutter: A Gentle Introduction»
