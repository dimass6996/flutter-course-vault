---
tags: [flutter, dart, json, serialization, api]
source_book: "Flutter in Action - Eric Windmill; Быстрый старт Flutter - А. Алеев"
difficulty: "продвинутый"
created: 2026-05-29
---

# JSON Serialization

## Ручная сериализация

```dart
import 'dart:convert';

// JSON → Dart
Map<String, dynamic> json = jsonDecode(responseString);
var user = User.fromJson(json);

// Dart → JSON
String jsonString = jsonEncode(user);

class User {
  final String name;
  final String email;
  
  User({required this.name, required this.email});
  
  factory User.fromJson(Map<String, dynamic> json) {
    return User(
      name: json['name'] as String,
      email: json['email'] as String,
    );
  }
  
  Map<String, dynamic> toJson() => {
    'name': name,
    'email': email,
  };
}
```

> Flutter не умеет Gson, и нужно создавать соответствующие данным классы и в них прописывать маппинг. — *А. Алеев*

## Автоматическая сериализация

### json_serializable

```yaml
dependencies:
  json_annotation: ^4.8.0
dev_dependencies:
  build_runner: ^2.3.0
  json_serializable: ^6.6.0
```

```dart
import 'package:json_annotation/json_annotation.dart';
part 'user.g.dart';

@JsonSerializable()
class User {
  final String name;
  @JsonKey(name: 'email_address')
  final String email;
  
  User({required this.name, required this.email});
  
  factory User.fromJson(Map<String, dynamic> json) => _$UserFromJson(json);
  Map<String, dynamic> toJson() => _$UserToJson(this);
}
```

Генерация: `flutter pub run build_runner build`

### Freezed (immutable data classes)

```yaml
dependencies:
  freezed_annotation: ^2.3.0
dev_dependencies:
  build_runner: ^2.3.0
  freezed: ^2.3.0
  json_serializable: ^6.6.0
```

```dart
@freezed
class User with _$User {
  const factory User({
    required String name,
    required String email,
  }) = _User;
  
  factory User.fromJson(Map<String, dynamic> json) => _$UserFromJson(json);
}
```

## Подходы к JSON маппингу

### Через IDE плагины
> Установите плагин `FlutterJsonBeanFactory` в Android Studio. Кликните правой кнопкой → New → JSONtoDartBeanAction. Скопируйте JSON и плагин сгенерирует классы. — *А. Алеев*

### Через кодогенерацию
- `json_serializable` + `build_runner` — стандартный подход
- `freezed` — для immutable моделей с JSON support

## Сравнение подходов

| Подход | Плюсы | Минусы |
|--------|-------|--------|
| Ручной | Простой, без зависимостей | Ошибки, много boilerplate |
| json_serializable | Автоматический, типобезопасный | Нужен build_runner |
| Freezed | Immutable, union types, copyWith | Сложнее настройка |

## Сравнение с Python

| Dart | Python |
|------|--------|
| `jsonDecode()` | `json.loads()` |
| `jsonEncode()` | `json.dumps()` |
| `fromJson()` factory | `@dataclass` / Pydantic |
| `json_serializable` | `dataclasses-json` / Pydantic |

## Источники
- *Flutter in Action*, гл. 10 §10.2 "JSON serialization"
- *Быстрый старт Flutter*, Урок 5 "Парсим JSON"

## См. также
- [[HTTP и Dio Networking]]
- [[Error Handling Patterns]]
