---
tags: [flutter, image-classification, tflite, cloud-vision-api, on-device]
source_book: "Mobile Deep Learning with TensorFlow Lite, ML Kit and Flutter"
difficulty: "эксперт"
---

# Image Classification On Device

## Два подхода к классификации изображений

### 1. Cloud Vision API
- Использует Google Cloud
- Высокая точность
- Требует интернет
- Оплачивается по использованию

### 2. On-device TFLite модель
- Работает **без интернета**
- Низкая задержка
- Меньше точность (но достаточная для многих задач)
- Бесплатно

## Создание кастомной TFLite модели

### Архитектура проекта

```
Датасет → Обучение модели (Colab) → Конвертация в .tflite → Flutter App
```

### Шаги

1. **Подготовка датасета** — сбор и разметка изображений
2. **Обучение модели** — с использованием Google Colaboratory
3. **Конвертация** — из TensorFlow в TFLite формат
4. **Интеграция в Flutter** — загрузка модели и inference

## Интеграция с Flutter

### Выбор между двумя моделями

Приложение может предложить пользователю выбор:
- **Cloud Vision API** — для высокой точности
- **On-device TFLite** — для скорости и offline работы

### Пример кода (on-device)

```dart
// Загрузка и классификация
var recognitions = await Tflite.runModelOnImage(
  path: imagePath,
  imageMean: 127.5,
  imageStd: 127.5,
  numResults: 5,
  threshold: 0.1,
);

// Обновление UI с результатами
setState(() {
  _results = recognitions;
});
```

## Камера в Flutter

### Camera plugin

```yaml
dependencies:
  camera: ^0.5.0
```

### Построение превью камеры

```dart
CameraController _controller;

void initCamera() async {
  final cameras = await availableCameras();
  _controller = CameraController(cameras[0], ResolutionPreset.medium);
  await _controller.initialize();
}
```

### Генерация подписей с камеры в реальном времени

Можно объединить камеру с моделью генерации подписей (image captioning):
- Получение кадра с камеры
- Прогон через модель
- Отображение подписи на экране

## Оптимизации

- Используйте `imageMean` и `imageStd` для нормализации входных данных
- Уменьшите разрешение изображения перед inference
- Используйте **GPU delegate** для ускорения на поддерживаемых устройствах

## Сравнение с Python

- Inference на TFLite ≈ `interpreter.invoke()` в Python (`tflite_runtime`)
- Подготовка изображения ≈ `np.array(image) / 255.0` в Python
- Выбор между cloud и on-device ≈ выбор между REST API и локальной моделью

## Связанные концепции

- [[TensorFlow_Lite_Integration]]
- [[ML_Kit_Integration]]
- [[Platform_Channels]]

## Источники

- *Mobile Deep Learning with TensorFlow Lite, ML Kit and Flutter*, Anubhav Singh, Rimjhim Bhadani, Глава 4: «Recognizing Plant Species»
