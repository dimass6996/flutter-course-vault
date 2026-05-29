---
tags: [flutter, key, widget, state, identity]
source_book: "Practical Flutter (Frank Zammetti)"
difficulty: "продвинутый"
---

# Keys in Flutter

## Зачем нужны ключи

Ключи позволяют Flutter **идентифицировать** виджеты при обновлении дерева. Когда фреймворк сравнивает старое и новое дерево виджетов, он использует `runtimeType` и `key`:

- Если `runtimeType` и `key` **совпадают** — виджет обновляется на месте
- Если **не совпадают** — старый элемент удаляется, создаётся новый

## Типы ключей

### LocalKey
Обеспечивает уникальность **только в пределах родительского элемента**:
- `ValueKey<T>` — ключ на основе значения (например, `ValueKey<String>('myItem')`)
- `ObjectKey` — ключ на основе identity объекта
- `UniqueKey` — уникальный ключ, каждый раз новый

### GlobalKey
Уникален **во всём приложении**. Позволяет:
- **Перемещать** виджет по дереву **без потери состояния**
- Получать доступ к `currentWidget`, `currentState`, `currentContext`

```dart
GlobalKey _btnKey = GlobalKey();

// В виджете:
key: _btnKey,

// Доступ к свойствам:
((_btnKey.currentWidget as RaisedButton).child as Text).data
```

## Когда использовать ключи

- **Не используйте** ключи «просто так» — это чуждо реактивной природе Flutter
- Используйте при работе со **списками**, где элементы могут менять порядок
- `GlobalKey` полезен для `Form` — через `_formKey.currentState.validate()` и `_formKey.currentState.save()`

## Пример с Form

```dart
GlobalKey<FormState> _formKey = GlobalKey<FormState>();

// В виджете Form:
Form(key: _formKey, child: ...)

// Проверка и сохранение:
if (_formKey.currentState.validate()) {
  _formKey.currentState.save();
}
```

## Сравнение с C++/Python

- `ValueKey` ≈ хеш-ключ в `std::unordered_map` (Python `dict`)
- `GlobalKey` ≈ глобальный идентификатор (UUID) для доступа к объекту из любого места
- `UniqueKey` ≈ `id(obj)` в Python или `reinterpret_cast<uintptr_t>(ptr)` — каждый раз новый

## Связанные концепции

- [[Widget_Lifecycle]]
- [[Widget_vs_Element_vs_RenderObject]]

## Источники

- *Practical Flutter*, Frank Zammetti, Глава 3 (секция «Keys» и «Forms»)
