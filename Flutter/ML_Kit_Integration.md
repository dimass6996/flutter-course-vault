---
tags: [flutter, ml-kit, firebase, face-detection, text-recognition, vision]
source_book: "Mobile Deep Learning with TensorFlow Lite, ML Kit and Flutter"
difficulty: "эксперт"
---

# ML Kit Integration

## Что такое Firebase ML Kit

**Firebase ML Kit** — SDK для мобильных разработчиков, упрощающий интеграцию ML в приложения. Предоставляет API для типовых задач:

- **Face Detection** — обнаружение лиц
- **Text Recognition** — распознавание текста (OCR)
- **Barcode Scanning** — сканирование штрих-кодов
- **Image Labeling** — классификация изображений
- **Landmark Recognition** — распознавание достопримечательностей

## Два режима работы

| Режим | Описание |
|-------|----------|
| **On-device** | Работает без интернета, быстрее, меньше точность |
| **Cloud-based** | Хостится на Google Cloud Platform, выше точность |

Если готовых API не хватает, можно создать **кастомные TFLite модели** и загрузить их через Firebase Console. ML Kit выступает API-слоем между моделями и приложением.

## Face Detection с Flutter

### Зависимости

```yaml
dependencies:
  firebase_ml_vision: ^0.9.0
  image_picker: ^0.6.0
```

### Архитектура приложения

1. **Экран 1**: выбор изображения (галерея или камера)
2. **Экран 2**: анализ изображения
   - Получение файла изображения
   - Анализ для обнаружения лиц
   - Разметка обнаруженных лиц
   - Отображение результата

### Код детекции

```dart
final FirebaseVisionImage visionImage = 
    FirebaseVisionImage.fromFile(imageFile);
final FaceDetector faceDetector = FirebaseVision.instance.faceDetector(
  FaceDetectorOptions(
    enableContours: true,
    enableClassification: true,
  )
);
List<Face> faces = await faceDetector.processImage(visionImage);
```

## Другие ML Kit API

### Text Recognition
```dart
final TextRecognizer textRecognizer = 
    FirebaseVision.instance.textRecognizer();
RecognizedText text = await textRecognizer.processImage(visionImage);
```

### Image Labeling
```dart
final ImageLabeler labeler = FirebaseVision.instance.imageLabeler();
List<ImageLabel> labels = await labeler.processImage(visionImage);
```

## Интеграция с другими ML-фреймворками

| Фреймворк | Платформа | Описание |
|-----------|-----------|----------|
| **Firebase ML Kit** | Android/iOS | API для типовых ML-задач |
| **Core ML** | iOS | Apple ML фреймворк (30+ типов слоёв) |
| **Caffe2** | Android/iOS | Facebook, легковесный, Python/C++ API |
| **TensorFlow Lite** | Android/iOS | Google, конвертация из TF моделей |

## Сравнение с Python

- ML Kit ≈ библиотека высокого уровня (как `transformers.pipeline()` в Python)
- Face Detection API ≈ `cv2.CascadeClassifier` + `dlib` в Python
- TFLite в Flutter ≈ `tflite_runtime` в Python

## Связанные концепции

- [[TensorFlow_Lite_Integration]]
- [[Image_Classification_On_Device]]
- [[Platform_Channels]]

## Источники

- *Mobile Deep Learning with TensorFlow Lite, ML Kit and Flutter*, Anubhav Singh, Rimjhim Bhadani, Глава 2: «Mobile Vision — Face Detection Using On-Device Models»
