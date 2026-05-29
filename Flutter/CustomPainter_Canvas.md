---
tags: [flutter, custom-painter, canvas, painting, graphics]
source_book: "Flutter Recipes (Fu Cheng)"
difficulty: "эксперт"
---

# CustomPainter и Canvas

## Зачем нужен CustomPaint

Если стандартных виджетов недостаточно для отрисовки, можно использовать `CustomPaint` — виджет, предоставляющий **холст (canvas)** для рисования произвольных элементов.

## CustomPaint виджет

### Параметры конструктора

| Параметр | Тип | Описание |
|----------|-----|----------|
| `painter` | `CustomPainter` | Рисует **до** дочернего виджета |
| `foregroundPainter` | `CustomPainter` | Рисует **после** дочернего виджета |
| `size` | `Size` | Размер холста |
| `child` | `Widget` | Дочерний виджет |

Порядок отрисовки: `painter` → `child` → `foregroundPainter`

## Создание CustomPainter

```dart
class Shapes extends CustomPainter {
  @override
  void paint(Canvas canvas, Size size) {
    // Прямоугольник
    Rect rect = Offset(5, 5) & (size - Offset(5, 5));
    canvas.drawRect(
      rect,
      Paint()
        ..color = Colors.red
        ..strokeWidth = 2
        ..style = PaintingStyle.stroke,
    );
    
    // Круг
    canvas.drawCircle(
      Offset(size.width / 2, size.height / 2),
      50,
      Paint()..color = Colors.blue,
    );
  }

  @override
  bool shouldRepaint(CustomPainter oldDelegate) => false;
}
```

## Методы Canvas

| Метод | Описание |
|-------|----------|
| `drawArc()` | Дуга |
| `drawCircle()` | Круг |
| `drawImage()` | Изображение |
| `drawLine()` | Линия между двумя точками |
| `drawOval()` | Овал |
| `drawParagraph()` | Текст |
| `drawRect()` | Прямоугольник |
| `drawRRect()` | Прямоугольник со скруглёнными углами |

## Использование

```dart
class CustomShapes extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Container(
      width: 300,
      height: 300,
      child: CustomPaint(
        painter: Shapes(),
        child: Center(child: Text('Hello World')),
      ),
    );
  }
}
```

## shouldRepaint

Метод `shouldRepaint()` определяет, нужно ли **перерисовывать** при изменении данных. Возвращайте `true` только когда данные действительно изменились — это **критично для производительности**.

## Сравнение с C++/Python

- `Canvas` ≈ `Graphics` объект в Qt (C++) или `PIL.ImageDraw` в Python
- `Paint` ≈ `QPen`/`QBrush` в Qt
- `CustomPainter` ≈ callback отрисовки в `paintEvent()` (Qt) или `on_draw()` (Matplotlib)
- `shouldRepaint` ≈ dirty flag в графических системах

## Связанные концепции

- [[Flutter_Rendering_Pipeline]]
- [[Animations]]
- [[Performance_Optimization_Flutter]]

## Источники

- *Flutter Recipes*, Fu Cheng, Глава 13, Рецепт 13-5: «Painting Custom Elements»
