---
tags: [flutter, platform_channels, native, ios, android]
source_book: "Beginning Flutter - Marco Napoli"
difficulty: "эксперт"
created: 2026-05-29
---

# Platform Channels

Platform Channels позволяют Flutter приложению отправлять и получать сообщения от нативного кода (iOS/Android).

## Архитектура

```
┌─────────────────┐
│  Flutter (Dart)  │  ← Client side
├─────────────────┤
│ MethodChannel    │  ← Канал связи
├─────────────────┤
│  iOS (Swift) /   │  ← Host side
│  Android (Kotlin)│
└─────────────────┘
```

## Типы каналов

| Канал | Назначение |
|-------|-----------|
| `MethodChannel` | Вызов методов (request-response) |
| `BasicMessageChannel` | Обмен строковыми сообщениями |
| `EventChannel` | Поток событий (stream) |

## Flutter стора (Dart)

```dart
class PlatformService {
  static const platform = MethodChannel('com.example/my_channel');
  
  static Future<String> getPlatformVersion() async {
    try {
      final String version = await platform.invokeMethod('getPlatformVersion');
      return version;
    } on PlatformException catch (e) {
      return 'Failed: ${e.message}';
    }
  }
}
```

## iOS стора (Swift)

```swift
@UIApplicationMain
class AppDelegate: FlutterAppDelegate {
  override func application(
    _ application: UIApplication,
    didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
  ) -> Bool {
    let controller = window?.rootViewController as! FlutterViewController
    let channel = FlutterMethodChannel(
      name: "com.example/my_channel",
      binaryMessenger: controller.binaryMessenger
    )
    
    channel.setMethodCallHandler { (call, result) in
      if call.method == "getPlatformVersion" {
        result("iOS " + UIDevice.current.systemVersion)
      } else {
        result(FlutterMethodNotImplemented)
      }
    }
    
    return super.application(application, didFinishLaunchingWithOptions: launchOptions)
  }
}
```

## Android стора (Kotlin)

```kotlin
class MainActivity: FlutterActivity() {
  private val CHANNEL = "com.example/my_channel"
  
  override fun configureFlutterEngine(flutterEngine: FlutterEngine) {
    super.configureFlutterEngine(flutterEngine)
    
    MethodChannel(flutterEngine.dartExecutor.binaryMessenger, CHANNEL)
      .setMethodCallHandler { call, result ->
        if (call.method == "getPlatformVersion") {
          result.success("Android ${android.os.Build.VERSION.RELEASE}")
        } else {
          result.notImplemented()
        }
      }
  }
}
```

## EventChannel (стрим событий)

### Flutter (Dart)
```dart
const eventChannel = EventChannel('com.example/events');

Stream<String> get eventStream {
  return eventChannel.receiveBroadcastStream().map((event) => event as String);
}
```

### Android (Kotlin)
```kotlin
EventChannel(flutterEngine.dartExecutor.binaryMessenger, "com.example/events")
  .setStreamHandler(object : EventChannel.StreamHandler {
    override fun onListen(arguments: Any?, events: EventChannel.EventSink?) {
      // Отправка событий
      events?.success("event data")
    }
    override fun onCancel(arguments: Any?) {
      // Очистка
    }
  })
```

## Когда использовать Platform Channels

- Доступ к GPS, камере, Bluetooth
- Нативные UI компоненты
- Платёжные SDK
- Push-уведомления
- Всё, что не имеет Flutter плагина

## Безопасность

- Кодирование/декодирование через **StandardMessageCodec**
- Поддерживаемые типы: bool, int, double, String, List, Map, Uint8List
- Пользовательские типы нужно сериализовать

## Сравнение с C++/Python

| Концепция | Flutter Platform Channels | C++/Qt | Python |
|-----------|--------------------------|--------|--------|
| Мост к native | MethodChannel | Q_INVOKABLE + QML | ctypes / CFFI |
| События | EventChannel | signals/slots | callbacks |
| Кодировка | StandardMessageCodec | QVariant | pickle/JSON |

## Источники
- *Beginning Flutter*, гл. 12 "Writing Platform-Native Code"

## См. также
- [[Flutter Architecture - Three Trees]]
- [[Error Handling Patterns]]
