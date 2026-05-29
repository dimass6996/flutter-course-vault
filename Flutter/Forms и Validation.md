---
tags: [flutter, forms, validation, ui]
source_book: "Flutter in Action - Eric Windmill; Beginning Flutter - Marco Napoli"
difficulty: "продвинутый"
created: 2026-05-29
---

# Forms и валидация

## Form Widget

`Form` — контейнер для полей ввода с валидацией.

```dart
final _formKey = GlobalKey<FormState>();

Form(
  key: _formKey,
  child: Column(
    children: [
      TextFormField(
        validator: (value) {
          if (value == null || value.isEmpty) {
            return 'Введите текст';
          }
          return null;
        },
      ),
      ElevatedButton(
        onPressed: () {
          if (_formKey.currentState!.validate()) {
            _formKey.currentState!.save();
          }
        },
        child: Text('Отправить'),
      ),
    ],
  ),
)
```

## FormField Widgets

### TextFormField
- Основное поле ввода текста
- Поддерживает `validator`, `onSaved`, `onChanged`
- `InputDecoration` для стилизации

### DropdownButtonFormField
```dart
DropdownButtonFormField<String>(
  value: selectedValue,
  items: items.map((item) => DropdownMenuItem(
    value: item,
    child: Text(item),
  )).toList(),
  onChanged: (value) => setState(() => selectedValue = value),
  validator: (value) => value == null ? 'Выберите значение' : null,
)
```

## Управление состоянием формы

### GlobalKey<FormState>
- `_formKey.currentState!.validate()` — валидация всех полей
- `_formKey.currentState!.save()` — вызов `onSaved` для каждого поля
- `_formKey.currentState!.reset()` — сброс формы

### Form.onChange
```dart
Form(
  onChanged: () {
    // Вызывается при любом изменении в форме
    print('Form changed');
  },
)
```

### Form.onWillPop
```dart
Form(
  onWillPop: () async {
    // Подтверждение выхода из формы
    return await showDialog(
      context: context,
      builder: (ctx) => AlertDialog(
        title: Text('Покинуть форму?'),
        actions: [
          TextButton(onPressed: () => Navigator.pop(ctx, false), child: Text('Нет')),
          TextButton(onPressed: () => Navigator.pop(ctx, true), child: Text('Да')),
        ],
      ),
    );
  },
)
```

## FocusNodes

Управление фокусом между полями:
```dart
final _focusNode1 = FocusNode();
final _focusNode2 = FocusNode();

TextFormField(
  focusNode: _focusNode1,
  textInputAction: TextInputAction.next,
  onFieldSubmitted: (_) {
    FocusScope.of(context).requestFocus(_focusNode2);
  },
)

// Не забыть dispose!
@override
void dispose() {
  _focusNode1.dispose();
  _focusNode2.dispose();
  super.dispose();
}
```

## InputDecoration

```dart
TextFormField(
  decoration: InputDecoration(
    labelText: 'Email',
    hintText: 'user@example.com',
    prefixIcon: Icon(Icons.email),
    border: OutlineInputBorder(),
    errorStyle: TextStyle(color: Colors.red),
  ),
)
```

## Сравнение с Python/C++

| Концепция | Flutter | Python | C++ |
|-----------|---------|--------|-----|
| Валидация формы | `validator` callback | WTForms / Pydantic | QValidator (Qt) |
| Управление состоянием | `FormState` | Form instance | Custom |
| Фокус | `FocusNode` | N/A | `setFocus()` (Qt) |

## Источники
- *Flutter in Action*, гл. 5 "User interaction: Forms and gestures"
- *Beginning Flutter*, гл. 6 "Using the Form Widget to Validate Text Fields"

## См. также
- [[Widget Lifecycle]]
- [[Material Design Integration]]
