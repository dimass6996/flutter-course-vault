---
tags: [flutter, animation, tween, animation-controller, ticker]
source_book: "Practical Flutter (Frank Zammetti)"
difficulty: "продвинутый"
---

# Animations in Flutter

## Основные классы анимаций

Flutter предоставляет богатую поддержку анимаций. В основе лежат несколько ключевых классов:

### Ticker
- Посылает сигнал с регулярным интервалом (обычно **60 раз в секунду**)
- Каждый «тик» вызывает callback-функции

### Animation
- Содержит основную информацию об анимации
- Генерирует **число** на каждом тике — часть последовательности между двумя значениями
- Может изменяться **линейно** или с помощью кривых

### AnimationController
- Управляет анимацией: запуск, остановка, сброс, повтор
- Связывается с `Ticker` через параметр `vsync`
- `vsync` обычно связывается с объектом `State`, который наследуется от `TickerProviderStateMixin`

### Tween
- Определяет «промежуточную» анимацию — переход из одного состояния в другое
- Подклассы: `ColorTween`, `TextStyleTween`, `RectTween`, `SizeTween`

### Curve
- Определяет **временную функцию** анимации
- Подклассы: `Cubic`, `ElasticInOutCurve`, `Interval`, `Sawtooth`

## Пример: игровой цикл

```dart
// State наследуется от TickerProviderStateMixin
class GameScreenState extends State<GameScreen> 
    with TickerProviderStateMixin {
  
  AnimationController gameLoopController;
  Animation gameLoopAnimation;
  
  @override
  void initState() {
    super.initState();
    gameLoopController = AnimationController(
      vsync: this,
      duration: Duration(milliseconds: 1000)
    );
    gameLoopAnimation = Tween(begin: 0, end: 17).animate(
      CurvedAnimation(parent: gameLoopController, curve: Curves.linear)
    );
    gameLoopAnimation.addStatusListener((status) {
      if (status == AnimationStatus.completed) {
        gameLoopController.reset();
        gameLoopController.forward();
      }
    });
    gameLoopAnimation.addListener(gameLoop);
    gameLoopController.forward();
  }
}
```

## Как работает цепочка

```
Ticker (60 fps) 
  → AnimationController 
    → Animation (генерирует значения 0..17) 
      → Listener (ваш код обновляет позиции)
        → build() перерисовывает UI
```

Почему 0..17? `1000ms / 60fps ≈ 16.67ms ≈ 17ms` на кадр.

## Неявные vs Явные анимации

### Неявные (Implicit)
Виджеты, которые анимируют автоматически:
- `AnimatedContainer`
- `AnimatedCrossFade`
- `AnimatedDefaultTextStyle`
- `AnimatedOpacity`
- `AnimatedPositioned`
- `AnimatedSize`

### Явные (Explicit)
Требуют `AnimationController`:
- `SlideTransition`
- `ScaleTransition`
- `RotationTransition`
- `SizeTransition`
- `PositionedTransition`

### AlwaysStoppedAnimation
Специальный виджет для статичных значений анимации (например, фиксированный цвет):
```dart
valueColor: AlwaysStoppedAnimation(Colors.red)
```

## Сравнение с C++/Python

- `Ticker` ≈ игровой цикл (game loop) с фиксированным шагом времени
- `AnimationController` ≈ `Timer` + state machine (play/pause/stop/reset)
- `Tween` ≈ линейная интерполяция: `lerp(start, end, t)`
- `Curve` ≈ easing function (как в CSS `transition-timing-function`)

## Связанные концепции

- [[Widget_Lifecycle]]
- [[CustomPainter_Canvas]]
- [[Performance_Optimization_Flutter]]

## Источники

- *Practical Flutter*, Frank Zammetti, Глава 4 (Animations and Transitions), Глава 9 (FlutterHero game)
- *Beginning App Development with Flutter*, Rap Payne, Глава 5: «Responding to Gestures»
