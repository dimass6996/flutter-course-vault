---
tags: [dart, oop, mixins]
source_book: "Чернышев - Основы Dart / Dart By Example"
difficulty: "продвинутый"
---

# Mixins в Dart

## Что это

**Mixin** — это способ добавить поведение в класс без наследования. В Dart mixin — это полноценная фича языка, не декоратор как в Python.

### Сравнение:
```python
# Python — декораторы/миксины через множественное наследование
class JsonMixin:
    def to_json(self):
        return json.dumps(self.__dict__)

class User(JsonMixin, BaseModel):
    name: str
```

```dart
// Dart — mixin с ключевым словом mixin
mixin JsonMixin {
  Map<String, dynamic> toJson() => {'runtimeType': runtimeType};
}

class User extends BaseModel with JsonMixin {
  String name;
}
```

### Ключевые отличия от Python:
1. **`mixin`** — отдельное ключевое слово (не класс)
2. **`on`** — ограничение: `mixin A on B` — можно применить только к классам, наследующим B
3. Нет проблем с MRO (Method Resolution Order) — линеаризация чёткая
4. mixin **не может** иметь конструктор

### Пример с on:
```dart
mixin Swimmer on Animal {
  void swim() => print('$name is swimming'); // name от Animal
}

class Animal {
  String name;
}

class Duck extends Animal with Swimmer {} // OK
// class Car with Swimmer {} // Ошибка! Car не наследует Animal
```

### Когда использовать:
- Добавление横切关注点 (cross-cutting concerns): логирование, сериализация
- Поведение, которое не является «is-a» отношением
- Альтернатива множественному наследованию

(Чернышев, глава о миксинах; Dart By Example)
