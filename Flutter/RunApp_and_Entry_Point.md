---
tags: [flutter, basics, setup]
source_book: "Flutter in Action / Beginning Flutter"
difficulty: "базовый"
---

# runApp и точка входа Flutter

## main() → runApp() → Widget Tree

### Структура приложения:
```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());  // Точка входа
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});
  
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'My App',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.blue),
        useMaterial3: true,
      ),
      home: const HomePage(),
    );
  }
}
```

### Что делает runApp():
1. Создаёт корневой **RenderObject** (RenderView)
2. Прикрепляет виджет к **элементу дерева** (inflate)
3. Запускает **rendering pipeline** (layout → paint → composite)
4. Подключает **байндинг** (WidgetsFlutterBinding)

### MaterialApp vs Scaffold:
- **MaterialApp** — обёртка приложения: тема, навигация, локализация, routes
- **Scaffold** — экран: AppBar, Body, FAB, Drawer, BottomNav

### StatelessWidget vs StatefulWidget:
```dart
// StatelessWidget — без состояния, build() вызывается 1 раз
class Greeting extends StatelessWidget {
  final String name;
  const Greeting({super.key, required this.name});
  
  @override
  Widget build(BuildContext context) {
    return Text('Привет, $name!');
  }
}

// StatefulWidget — с состоянием, может перерисовываться
class Counter extends StatefulWidget {
  const Counter({super.key});
  
  @override
  State<Counter> createState() => _CounterState();
}

class _CounterState extends State<Counter> {
  int count = 0;
  
  @override
  Widget build(BuildContext context) {
    return Column(children: [
      Text('$count'),
      ElevatedButton(
        onPressed: () => setState(() => count++),
        child: const Text('+1'),
      ),
    ]);
  }
}
```

### Ключевой момент:
**Виджеты иммутабельны** — `setState()` не изменяет виджет, а **создаёт новый** build-цикл. Flutter сравнивает старое и новое дерево (reconciliation) и обновляет только изменившиеся элементы.

(Flutter in Action, глава 2; Beginning Flutter, глава 2)
