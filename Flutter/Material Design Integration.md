---
tags: [flutter, material, design, ui, theming]
source_book: "Flutter in Action - Eric Windmill; Быстрый старт Flutter - А. Алеев; Beginning Flutter - Marco Napoli"
difficulty: "базовый"
created: 2026-05-29
---

# Material Design Integration

## MaterialApp

Центральный виджет приложения:
```dart
MaterialApp(
  title: 'My App',
  theme: ThemeData(
    primarySwatch: Colors.blue,
    colorScheme: ColorScheme.fromSeed(seedColor: Colors.blue),
  ),
  darkTheme: ThemeData.dark(),
  home: MyHomePage(),
  debugShowCheckedModeBanner: false,
)
```

## Scaffold

Скелет приложения (аналог `<body>` в HTML):
```dart
Scaffold(
  appBar: AppBar(title: Text('Title')),
  body: Center(child: Text('Content')),
  floatingActionButton: FloatingActionButton(onPressed: () {}, child: Icon(Icons.add)),
  drawer: Drawer(child: ListView(...)),
  bottomNavigationBar: BottomNavigationBar(items: [...]),
)
```

## ThemeData

```dart
ThemeData(
  primarySwatch: Colors.blue,       // Основной цвет
  accentColor: Colors.orange,       // Акцентный цвет
  fontFamily: 'Roboto',             // Шрифт
  textTheme: TextTheme(
    headline1: TextStyle(fontSize: 32, fontWeight: FontWeight.bold),
    bodyText1: TextStyle(fontSize: 16),
  ),
  appBarTheme: AppBarTheme(
    elevation: 0,
    color: Colors.white,
  ),
)
```

Использование темы:
```dart
Theme.of(context).textTheme.headline1
Theme.of(context).primaryColor
```

## Важные Material виджеты

### Навигация
- `AppBar` — верхняя панель
- `BottomNavigationBar` — нижняя навигация
- `TabBar` + `TabBarView` — вкладки
- `Drawer` — боковое меню
- `Navigator` — стек навигации

### Кнопки
- `ElevatedButton` (бывший RaisedButton)
- `TextButton` (бывший FlatButton)
- `OutlinedButton`
- `IconButton`
- `FloatingActionButton`

### Ввод
- `TextField` / `TextFormField`
- `Checkbox`, `Radio`, `Switch`
- `Slider`
- `DropdownButton`

### Отображение
- `Card` — карточка с тенью
- `Chip` — маленький элемент
- `DataTable` — таблица
- `ListView`, `GridView` — списки

### Диалоги
```dart
showDialog(context: context, builder: (ctx) => AlertDialog(...));
showSnackBar(context, SnackBar(...));
showBottomSheet(context: context, builder: (ctx) => ...);
```

## Стилизация

### BoxDecoration
```dart
Container(
  decoration: BoxDecoration(
    color: Colors.white,
    borderRadius: BorderRadius.circular(8),
    boxShadow: [BoxShadow(color: Colors.grey, blurRadius: 4)],
  ),
)
```

### TextStyle
```dart
Text('Hello', style: TextStyle(
  fontSize: 24,
  fontWeight: FontWeight.bold,
  color: Colors.blue,
  letterSpacing: 1.5,
))
```

## Сравнение с C++/Qt

| Flutter Material | Qt Widgets |
|------------------|------------|
| MaterialApp | QApplication |
| Scaffold | QMainWindow |
| AppBar | QToolBar |
| Card | QFrame + shadow |
| AlertDialog | QMessageBox |

## Источники
- *Flutter in Action*, гл. 4 §4.2 "Structural widgets"
- *Быстрый старт Flutter*, Уроки 3-4
- *Beginning Flutter*, гл. 6 "Using Common Widgets"

## См. также
- [[Responsive Layouts]]
- [[Forms и Validation]]
- [[Widget Lifecycle]]
