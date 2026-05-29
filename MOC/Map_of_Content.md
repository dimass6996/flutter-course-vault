---
tags: [moc, index, course]
---

# 🗺️ Map of Content: Fullstack Инженерия

## 📚 Источники
- Чернышев С.А. — Основы Dart (2021)
- Davy Mitchell — Dart By Example
- Flutter na praktike
- Frank Zammetti — Practical Flutter
- Rap Payne — Beginning App Development with Flutter
- Fu Cheng — Flutter Recipes
- Anubhav Singh — Mobile Deep Learning with TFLite
- Eric Windmill — Flutter in Action
- Алеев — Быстрый старт Flutter
- Napoli — Beginning Flutter
- Abdulazeez Adeshina — Building Python Web APIs with FastAPI

---

## 🟦 Dart — Под капотом

### Типы и система типов
- [[Типы_данных_Dart]] — статическая типизация vs Python dynamic
- [[Null_Safety]] — sound null safety, nullable types (?)
- [[Generics]] — реифицированные дженерики (vs Python type hints, C++ templates)
- [[Records]] — анонимные структурированные типы (Dart 3)
- [[Collections]] — List, Set, Map, spread operator, collection for/if

### Ключевые слова
- [[Final_Const_Late]] — compile-time vs runtime, константы, lazy init
- [[Extension_Methods]] — расширение существующих классов

### ООП
- [[Mixins]] — множественное поведение без наследования
- [[Pattern_Matching]] — деструктуризация и проверки (Dart 3)

### Асинхронность и параллелизм
- [[Event_Loop]] — microtask queue vs event queue
- [[Futures_Async_Await]] — Future, async/await, async*, sync*
- [[Isolates]] — отдельная память, message passing (vs Python GIL)
- [[Streams и RxDart]] — реактивные потоки данных

### Компиляция
- [[Dart JIT vs AOT]] — Hot Reload vs native performance
- [[Dart VM Internals]] — GC, snapshots, event loop

---

## 🟩 Flutter — Архитектура и движок

### Три дерева
- [[Flutter Architecture - Three Trees]] — Widget → Element → RenderObject
- [[Widget_vs_Element_vs_RenderObject]] — детальное сравнение
- [[Flutter_Rendering_Pipeline]] — от виджета до пикселей (Skia)
- [[BuildContext_Explained]] — BuildContext = Element interface

### Жизненный цикл
- [[Widget Lifecycle]] — initState, build, dispose, dirty/clean states
- [[Widget_Lifecycle]] — StatefulWidget vs StatelessWidget

### State Management
- [[State_Management_Approaches]] — setState, Provider, BLoC, Redux, Riverpod
- [[State Management Flutter]] — сравнение подходов
- [[BLoC Pattern]] — Events/States, BlocProvider, бизнес-логика
- [[Reactive Programming Flutter]] — декларативный UI, Observer
- [[InheritedWidget_Dependency_Injection]] — DI через дерево виджетов
- [[Dependency Injection]] — get_it, injectable

### Навигация
- [[Navigation_Routing]] — Navigator 1.0/2.0, named routes, nested

### Рендеринг и UI
- [[Animations]] — Ticker→AnimationController→Tween→Curve
- [[CustomPainter_Canvas]] — CustomPaint, Canvas API
- [[Keys_In_Flutter]] — ValueKey, GlobalKey, ObjectKey, UniqueKey
- [[Responsive Layouts]] — MediaQuery, LayoutBuilder, Slivers
- [[Material Design Integration]] — ThemeData, Scaffold

### Сеть и данные
- [[HTTP и Dio Networking]] — http package, Dio, interceptors
- [[JSON Serialization]] — json_serializable, freezed, manual
- [[Forms и Validation]] — Form, TextFormField, validators

### Платформа
- [[Platform_Channels]] / [[Platform Channels]] — MethodChannel, EventChannel
- [[Error Handling Patterns]] — try-catch, async errors

### Тестирование
- [[Testing_In_Flutter]] — unit, widget, integration tests

### ML на устройстве
- [[TensorFlow_Lite_Integration]] — TFLite, model conversion
- [[ML_Kit_Integration]] — Firebase ML Kit, face detection
- [[Image_Classification_On_Device]] — on-device inference

### Оптимизация
- [[Performance_Optimization_Flutter]] — const, RepaintBoundary, DevTools

---

## 🟧 FastAPI — Бэкенд

### Основы
- [[FastAPI_Architecture]] — Starlette + Pydantic + Uvicorn
- [[FastAPI_Routing]] — APIRouter, path/query params, request body
- [[Pydantic_Validation]] — BaseModel, Field, валидация

### Безопасность
- [[Dependency_Injection_FastAPI]] — Depends, sub-dependencies
- [[Authentication_OAuth2_JWT]] — OAuth2, JWT, bcrypt, CORS

---

## 🟫 Docker

- [[Docker_Basics]] — контейнеризация, Dockerfile, Compose
