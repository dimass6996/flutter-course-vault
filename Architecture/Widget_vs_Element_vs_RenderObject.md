---
tags: [flutter, widget, element, renderobject, архитектура]
source_book: "Flutter Recipes (Fu Cheng)"
difficulty: "продвинутый"
---

# Widget vs Element vs RenderObject

## Три дерева Flutter

Flutter работает с тремя параллельными деревьями. Понимание их различий — ключ к пониманию фреймворка «под капотом».

### Widget

- **Неизменяемая** (immutable) конфигурация
- Описывает, *как* должен выглядеть UI
- Все поля `final`, устанавливаются в конструкторе
- Конструкторы используют только **именованные параметры**
- Может иметь одного или нескольких детей
- Создаётся быстро и дёшево

```dart
class MyWidget extends StatelessWidget {
  const MyWidget({Key key}) : super(key: key);
  // ...
}
```

### Element

- **Конкретный инстанс** Widget в определённом месте дерева
- Widget может быть инстанцирован 0 или N раз
- Процесс создания: **inflation** (через `Widget.createElement()`)
- Фреймворк **самостоятельно управляет** жизненным циклом элементов
- Виджет, связанный с элементом, может меняться со временем
- `BuildContext` — это на самом деле интерфейс класса `Element`

### RenderObject

- Вычисляет **размеры и позиции** элементов
- Составляет render tree, корень — `RenderView`
- `RenderObject` определяет базовый layout-протокол: `layout(Constraints)`
- Родитель передаёт `Constraints` детям, дети возвращают размеры

## Аналогия для C++/Python разработчика

Если провести параллель:
- **Widget** ≈ конфигурационный файл (декларативное описание)
- **Element** ≈ экземпляр класса, хранящий состояние и жизненный цикл
- **RenderObject** ≈ объект, отвечающий за физическую отрисовку (аналог render pass в graphics pipeline)

## Важные замечания

- Если `parentUsesSize == true` в методе `layout()`, то при изменении layout ребёнка потребуется перерасчёт и родителя
- Информация layout хранится в свойстве `parentData`
- Виджеты для layout делятся на:
  - `SingleChildRenderObjectWidget` — один ребёнок
  - `MultiChildRenderObjectWidget` — несколько детей
- `RenderObjectWidget` конфигурирует `RenderObjectElement`, который оборачивает `RenderObject`

## Flutter Inspector

В Android Studio можно видеть оба дерева: *View → Tool Windows → Flutter Inspector*. Верхняя панель — widgets tree, нижняя — render tree.

## Связанные концепции

- [[Flutter_Rendering_Pipeline]]
- [[BuildContext_Explained]]
- [[Widget_Lifecycle]]

## Источники

- *Flutter Recipes*, Fu Cheng, Глава 4, Рецепт 4-1: «Understanding Widgets»
- *Beginning App Development with Flutter*, Rap Payne, Глава 3
- *Practical Flutter*, Frank Zammetti, Глава 1
