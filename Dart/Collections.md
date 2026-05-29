---
tags: [dart, types, collections]
source_book: "Dart By Example / Чернышев"
difficulty: "продвинутый"
---

# Коллекции в Dart

## List, Set, Map — под капотом

### List:
```dart
// Неизменяемый (compile-time)
const list = [1, 2, 3]; // List<int>

// Типизированный
var typed = <String>['a', 'b'];

// Spread operator
var combined = [...list1, ...list2]; // Как *list в Python

// Collection if/for
var filtered = [
  for (var item in items)
    if (item.isActive) item.name,
];
```

### Сравнение с Python:
```python
# Python list comprehension
filtered = [item.name for item in items if item.is_active]
```
Dart collection for/if — аналог list comprehension!

### Set:
```dart
var set = {1, 2, 3}; // Set<int>, не Map!
var union = set1.union(set2);
var intersection = set1.intersection(set2);
```

### Map:
```dart
var map = {'key': 'value'};
map['newKey'] = 'newValue';
map.putIfAbsent('key', () => 'default'); // setdefault в Python

// Spread
var merged = {...map1, ...map2};
```

### Generics в коллекциях:
```dart
List<int> numbers = []; // Строгая типизация
var numbers2 = <int>[]; // Тоже самое

// Без типа — List<dynamic> (избегать!)
var bad = []; // dynamic
```

### Итерация:
```dart
// map, where, reduce — как в Python
items.where((i) => i.active).map((i) => i.name).toList();

// fold (аналог reduce)
var sum = numbers.fold(0, (acc, n) => acc + n);
```

(Dart By Example, глава о коллекциях; Чернышев)
