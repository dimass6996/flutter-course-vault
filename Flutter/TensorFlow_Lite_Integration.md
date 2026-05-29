---
tags: [flutter, tensorflow-lite, tflite, ml-kit, machine-learning, on-device]
source_book: "Mobile Deep Learning with TensorFlow Lite, ML Kit and Flutter"
difficulty: "эксперт"
---

# TensorFlow Lite Integration

## Что такое TensorFlow Lite

**TensorFlow Lite** — облегчённая версия TensorFlow для запуска ML-моделей на мобильных устройствах (Android/iOS). Обеспечивает:
- Низкую задержку (latency)
- Оптимизацию для мобильного железа
- Работу **без интернета** (on-device)
- Приватность данных (данные не покидают устройство)

## Архитектура

```
TensorFlow Model (.pb/.h5)
  → TF Lite Converter
    → TensorFlow Lite Model (.tflite)
      → Mobile App (Android/iOS/Flutter)
```

## Конвертация моделей

### Через Python API

```python
# Из SavedModel
converter = tf.lite.TFLiteConverter.from_saved_model('/tf_model')
tflite_model = converter.convert()

# Из Keras
converter = tf.lite.TFLiteConverter.from_keras_model(model)
tflite_model = converter.convert()
```

### Через CLI

```bash
tflite_convert \
  --saved_model_dir=/tf_model \
  --output_file=/tflite_model.tflite
```

### Методы конвертации

| Метод | Описание |
|-------|----------|
| `TFLiteConverter.from_saved_model()` | Конвертация SavedModel директорий |
| `TFLiteConverter.from_keras_model()` | Конвертация tf.keras моделей |
| `TFLiteConverter.from_concrete_functions()` | Конвертация конкретных функций |

## Интеграция с Flutter

### Зависимость в pubspec.yaml

```yaml
dependencies:
  tflite_flutter: ^0.9.0
```

### Использование модели

```dart
// Загрузка модели
var result = await Tflite.runModelOnImage(
  path: imagePath,
  numResults: 5,
  threshold: 0.1,
);
```

## Зачем on-device ML

1. **Производительность**: CPU мобильныхустройств не приспособлен для ML — AI-чипы решают эту проблему
2. **Приватность**: данные не отправляются в облако
3. **Offline**: работа без интернета
4. **Низкая задержка**: нет сетевых запросов

## Примеры задач

- Распознавание лиц (Face Detection)
- Распознавание текста (OCR)
- Сканирование штрих-кодов
- Классификация изображений
- Распознавание объектов

## Оптимизация моделей

При конвертации можно применять:
- **Квантизация** — уменьшение точности весов (float32 → int8)
- **Прунинг** — удаление неиспользуемых связей
- **Кластеризация** — группировка весов

## Сравнение с Python

- TFLite ≈ оптимизированная версия TensorFlow для edge-устройств
- Конвертация из `.h5`/`.pb` в `.tflite` — аналогично экспорту ONNX
- В Python можно протестировать модель перед конвертацией

## Связанные концепции

- [[ML_Kit_Integration]]
- [[Image_Classification_On_Device]]
- [[Platform_Channels]]

## Источники

- *Mobile Deep Learning with TensorFlow Lite, ML Kit and Flutter*, Anubhav Singh, Rimjhim Bhadani, Глава 1: «Introduction to Deep Learning for Mobile»
