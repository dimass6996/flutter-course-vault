---
tags: [flutter, dart, setup, dependencies]
source_book: "Flutter in Action / Practical Flutter"
difficulty: "базовый"
---

# pubspec.yaml — зависимости Flutter проекта

## Манифест проекта

`pubspec.yaml` — аналог `package.json` (Node.js), `requirements.txt` (Python), `Cargo.toml` (Rust), `CMakeLists.txt` (C++).

### Структура:
```yaml
name: my_app              # Имя пакета
description: "Описание"    # Описание
version: 1.0.0+1          # Версия + build number

environment:
  sdk: '>=3.0.0 <4.0.0'  # Минимальная версия Dart SDK
  flutter: '>=3.10.0'     # Минимальная версия Flutter

dependencies:
  flutter:
    sdk: flutter           # Сам Flutter SDK
  http: ^1.1.0             # HTTP-клиент
  dio: ^5.3.2              # Продвинутый HTTP
  provider: ^6.0.5         # State management
  bloc: ^8.1.2             # BLoC pattern
  
dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^3.0.0
  build_runner: ^2.4.6     # Для code generation
  json_serializable: ^6.7.1

flutter:
  uses-material-design: true
  assets:
    - assets/images/       # Ресурсы
  fonts:
    - family: CustomFont
      fonts:
        - asset: assets/fonts/Custom-Regular.ttf
```

### Semver и caret (^):
```yaml
http: ^1.1.0   # >=1.1.0 <2.0.0 (только мажорная фиксирована)
dio: 5.3.2      # Точная версия
provider: '>=6.0.0 <7.0.0'  # Явный диапазон
```

### Основные команды:
```bash
flutter pub get              # Установить зависимости
flutter pub upgrade          # Обновить до последних совместимых
flutter pub outdated         # Показать устаревшие
flutter pub add dio          # Добавить пакет
flutter pub remove dio       # Удалить пакет
```

### pubspec.lock:
- Автоматически генерируется
- Фиксирует **точные** версии всех транзитивных зависимостей
- Аналог `package-lock.json` или `Pipfile.lock`
- **Коммитить** в git (для приложений)

(Practical Flutter, глава о настройке; Flutter in Action, глава 1)
