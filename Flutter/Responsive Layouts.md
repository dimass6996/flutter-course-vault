---
tags: [flutter, layout, responsive, adaptive, ui]
source_book: "Flutter in Action - Eric Windmill; Beginning Flutter - Marco Napoli"
difficulty: "продвинутый"
created: 2026-05-29
---

# Responsive и Adaptive Layouts

## Основные layout-виджеты

### Row и Column
- `Row` — горизонтальное расположение
- `Column` — вертикальное расположение
- Нет `RelativeLayout` или `LinearLayout` — всё через Row/Column

```dart
Row(
  mainAxisAlignment: MainAxisAlignment.spaceBetween,
  crossAxisAlignment: CrossAxisAlignment.center,
  children: [
    Expanded(flex: 2, child: Text('Left')),
    Expanded(flex: 1, child: Text('Right')),
  ],
)
```

### Expanded и Flexible
- `Expanded` — занимает всё доступное пространство (как `weight` в `LinearLayout`)
- `Flexible` — позволяет дочернему элементу быть меньше

### Stack
- Позиционирование элементов друг поверх друга
- `Positioned` для точного позиционирования

## MediaQuery

Получение размеров экрана и параметров устройства:
```dart
MediaQuery.of(context).size.width
MediaQuery.of(context).size.height
MediaQuery.of(context).orientation
MediaQuery.of(context).padding
```

## LayoutBuilder

Адаптивный layout на основе доступного пространства:
```dart
LayoutBuilder(
  builder: (context, constraints) {
    if (constraints.maxWidth > 600) {
      return WideLayout();
    } else {
      return NarrowLayout();
    }
  },
)
```

## Orientation Builder

```dart
OrientationBuilder(
  builder: (context, orientation) {
    return orientation == Orientation.portrait
      ? Column(children: [...])
      : Row(children: [...]);
  },
)
```

## Responsive подходы

### 1. MediaQuery
- Получает реальные размеры экрана устройства
- Подходит для адаптации на основе пикселей

### 2. LayoutBuilder
- Основан на доступном пространстве виджета
- Подходит для компоновки на уровне виджета

### 3. Ориентация
```dart
// Проверка ориентации
if (MediaQuery.of(context).orientation == Orientation.portrait) {
  return Column(children: [...]);
} else {
  return Row(children: [...]);
}
```

## Адаптивные паттерны

### Mobile-first
1. Сначала мобильный layout (Column)
2. Затем адаптация для широких экранов (Row + Expanded)

### Breakpoints
```dart
double mobileBreakpoint = 600;
double tabletBreakpoint = 1024;

Widget build(BuildContext context) {
  double width = MediaQuery.of(context).size.width;
  if (width < mobileBreakpoint) return MobileLayout();
  if (width < tabletBreakpoint) return TabletLayout();
  return DesktopLayout();
}
```

## CustomScrollView и Slivers

Для сложных скроллящихся layout:
```dart
CustomScrollView(
  slivers: [
    SliverAppBar(expandedHeight: 200, floating: true),
    SliverList(delegate: SliverChildListDelegate([...items...])),
    SliverGrid(delegate: ..., gridDelegate: ...),
  ],
)
```

## Сравнение с C++/Qt

| Flutter | Qt (C++) |
|---------|----------|
| Row / Column | QHBoxLayout / QVBoxLayout |
| Stack | QStackedLayout |
| Expanded | stretch factor |
| MediaQuery | QDesktopWidget.screenGeometry() |
| LayoutBuilder | QLayout.sizeHint() |

## Источники
- *Flutter in Action*, гл. 4 "Flutter UI: Important widgets, themes, and layout"
- *Beginning Flutter*, гл. 9-10 "Creating Scrolling Lists", "Building Layouts"

## См. также
- [[Material Design Integration]]
- [[Widget Lifecycle]]
