---
tags: [flutter, platform-channel, native, MethodChannel, iOS, Android]
source_book: "Beginning Flutter (Marco Napoli)"
difficulty: "эксперт"
---

# Platform Channels

## Что такое Platform Channels

Platform channels позволяют Flutter-приложению вызывать **нативный код** платформы (iOS/Android). Это необходимо для доступа к функциям, не имеющим Flutter-аналогов: камера, GPS, Bluetooth, датчики и т.д.

## Архитектура

```
Flutter (Dart) ←→ Platform Channel ←→ Native (Kotlin/Swift)
```

### Клиентская сторона (Flutter)

```dart
// Создание канала с уникальным именем
static const _methodChannel = const MethodChannel(
  'platformchannel.companyname.com/deviceinfo'
);

// Вызов нативного метода
Future<String> getDeviceInfo() async {
  final String result = await _methodChannel.invokeMethod('getDeviceInfo');
  return result;
}
```

### Хостовая сторона — iOS (Swift)

```swift
let deviceInfoChannel = FlutterMethodChannel(
  name: "platformchannel.companyname.com/deviceinfo",
  binaryMessenger: registrar.messenger()
)

deviceInfoChannel.setMethodCallHandler { (call, result) in
  if call.method == "getDeviceInfo" {
    // Получение данных устройства
    result(deviceInfo)
  }
}
```

### Хостовая сторона — Android (Kotlin)

```kotlin
MethodChannel(flutterEngine.dartExecutor.binaryMessenger, 
    "platformchannel.companyname.com/deviceinfo")
  .setMethodCallHandler { call, result ->
    if (call.method == "getDeviceInfo") {
      result.success(deviceInfo)
    }
  }
```

## Типы каналов

| Канал | Описание |
|-------|----------|
| `MethodChannel` | Асинхронные вызовы методов (самый частый) |
| `EventChannel` | Поток событий от нативной стороны (как Stream) |
| `BasicMessageChannel` | Простые сообщения в обе стороны |

## Важные моменты

- Имя канала должно быть **уникальным** (обычно используется `reverse.domain/channel`)
- `MethodChannel` используется в `async` методах
- Данные сериализуются через **стандартный кодек** (аналог protobuf)
- На стороне Flutter канал создаётся как `static const` (неизменяемый)
- На iOS используется `FlutterMethodChannel`
- На Android используется `MethodChannel`

## Сравнение с C++/Python

- Platform Channels ≈ **IPC** (Inter-Process Communication) в C++
- `MethodChannel` ≈ RPC (Remote Procedure Call)
- Сериализация ≈ как pickle в Python или protobuf в C++
- Архитектура похожа на **client-server** с мостом между процессами

## Связанные концепции

- [[Flutter_Rendering_Pipeline]]
- [[Performance_Optimization_Flutter]]

## Источники

- *Beginning Flutter*, Marco Napoli, Глава 12: Platform Channels (поиск в Beginning_Flutter_a_hands_on_guide_to_app_development_by_Napoli.txt)
