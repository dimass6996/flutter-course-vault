---
tags: [flutter, inheritedwidget, dependency-injection, di, state]
source_book: "Flutter Recipes (Fu Cheng)"
difficulty: "продвинутый"
---

# InheritedWidget и Dependency Injection

## Что такое InheritedWidget

`InheritedWidget` — это специальный виджет Flutter, который позволяет **эффективно передавать данные вниз по дереву** без необходимости передавать их через конструктор каждого промежуточного виджета.

## Как это работает

1. `InheritedWidget` оборачивает часть дерева виджетов
2. Дочерние виджеты вызывают `context.inheritFromWidgetOfExactType<MyInherited>()` для получения данных
3. При вызове `inheritFromWidgetOfExactType` дочерний виджет **регистрирует зависимость**
4. Когда `InheritedWidget` обновляется, все зависимые виджеты **автоматически перестраиваются**

## Методы BuildContext для работы с InheritedWidget

- `inheritFromWidgetOfExactType(T)` — получить и **зарегистрировать** зависимость
- `ancestorInheritedElementForWidgetOfExactType(T)` — получить **без** регистрации
- `inheritFromElement(element)` — регистрация напрямую через Element

## Аналогия с C++/Python

Это похоже на:
- **Service Locator** паттерн в C++ (где сервис регистрируется глобально, а клиенты запрашивают его)
- **Dependency Injection** в Python (как в `injector` или `dependency_injector`)
- Реактивные потоки данных (как `Observable` в Rx или `signals`)

## На чём построены современные подходы

На основе `InheritedWidget` построены:
- [[State_Management_Approaches|Provider]]
- [[State_Management_Approaches|BLoC]]
- `scoped_model`

> `InheritedWidget` — это **фундаментальный механизм** Flutter для dependency injection. Все современные пакеты управления состоянием используют его под капотом.

## Связанные концепции

- [[BuildContext_Explained]]
- [[State_Management_Approaches]]
- [[Widget_Lifecycle]]

## Источники

- *Flutter Recipes*, Fu Cheng, Глава 4, Рецепт 4-5: «Understanding Inherited Widget»
- *Beginning App Development with Flutter*, Rap Payne, Глава 9: «Managing State»
