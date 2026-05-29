---
tags: [flutter, widget, lifecycle, state, архитектура]
source_book: "Beginning App Development with Flutter (Rap Payne)"
difficulty: "продвинутый"
---

# Widget Lifecycle

## StatelessWidget Lifecycle

StatelessWidget имеет простой жизненный цикл:

```
Constructor → build()
```

Метод `build()` вызывается в трёх случаях:
1. При **первом создании** виджета
2. Когда **родитель** виджета изменился
3. Когда изменился **InheritedWidget**, от которого виджет зависит

## StatefulWidget Lifecycle

StatefulWidget состоит из **двух классов**:
- `StatefulWidget` — пересоздаётся при изменении конфигурации
- `State` — **сохраняется** (persist), что повышает производительность

```
createState() → Constructor → initState() → didChangeDependencies() 
  → build() → [setState()] → didUpdateWidget() → dispose()
```

### Методы жизненного цикла

| Метод | Когда вызывается |
|-------|-----------------|
| `createState()` | Создаёт объект State |
| `initState()` | **Один раз** при вставке объекта в дерево |
| `didChangeDependencies()` | После `initState()` и при изменении зависимых InheritedWidget |
| `build()` | Каждый раз при необходимости перерисовки UI |
| `didUpdateWidget(oldWidget)` | Когда родитель пересоздаёт виджет с новой конфигурацией |
| `setState()` | Уведомляет фреймворк об изменении состояния |
| `dispose()` | При **удалении** элемента из дерева |

## Важные правила

- `State` может **пережить** пересоздание StatefulWidget — это оптимизация
- Если StatefulWidget удалён из дерева и вставлен обратно — создаётся **новый** объект State
- `GlobalKey` может переиспользовать State без пересоздания, но это **дорого**
- Новые значения состояния устанавливаются **внутри** `setState()`

## Сравнение с C++/Python

- `initState()` ≈ конструктор с отложенной инициализацией (аналог `__init__` в Python, но вызывается после вставки в дерево)
- `dispose()` ≈ деструктор (`__del__` в Python, `~Class()` в C++)
- `setState()` ≈ паттерн Observer/Signal — уведомление системы об изменении данных

## Dirty vs Clean состояния

- **Clean**: виджет стабилен, build не нужен
- **Dirty**: состояние изменилось, нужен вызов `build()`

## Связанные концепции

- [[Widget_vs_Element_vs_RenderObject]]
- [[State_Management_Approaches]]
- [[Keys_In_Flutter]]

## Источники

- *Beginning App Development with Flutter*, Rap Payne, Глава 3: «Everything Is Widgets» и Глава 9: «Managing State»
- *Flutter Recipes*, Fu Cheng, Глава 4
