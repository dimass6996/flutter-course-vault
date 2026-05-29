---
tags: [dart, oop, classes]
source_book: "Чернышев - Основы Dart / Dart By Example"
difficulty: "базовый"
---

# Абстрактные классы в Dart

## Зачем

Абстрактный класс — это класс, который **нельзя инстанцировать напрямую**. Он определяет контракт (интерфейс) для наследников.

### Сравнение:
```python
# Python — ABC (Abstract Base Class)
from abc import ABC, abstractmethod
class Animal(ABC):
    @abstractmethod
    def speak(self): ...

class Dog(Animal):
    def speak(self): return "Woof"
```

```cpp
// C++ — чисто виртуальные методы
class Animal {
    virtual void speak() = 0;  // pure virtual
};
```

```dart
// Dart — abstract class
abstract class Animal {
  // Абстрактный метод — без реализации
  void speak();
  
  // Обычный метод — с реализацией (наследники получат)
  void breathe() => print('breathing...');
}

class Dog extends Animal {
  @override
  void speak() => print('Woof!');
}

// Animal a = Animal(); // Ошибка! Нельзя создать экземпляр abstract class
Animal a = Dog(); // OK — переменная типа Animal, объект типа Dog
```

### Ключевые моменты:
- Абстрактный класс **может** иметь методы с реализацией (в отличие от интерфейса)
- Может иметь конструктор (для вызова через `super` в наследниках)
- Абстрактный метод = метод без тела (заканчивается `;`)
- Наследник **обязан** реализовать все абстрактные методы

### Abstract class vs Interface:
- **abstract class**: «is-a» отношение, может иметь state и реализацию
- **interface** (через implements): «can-do» отношение, только контракт
- В Dart любой класс может быть интерфейсом через `implements`

(Чернышев, глава о классах; Dart By Example)
