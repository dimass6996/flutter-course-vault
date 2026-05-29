---
tags: [dart, компиляция, jit, aot, производительность]
source_book: "Flutter in Action - Eric Windmill; Быстрый старт Flutter - А. Алеев"
difficulty: "продвинутый"
created: 2026-05-29
---

# Dart: JIT vs AOT компиляция

Dart поддерживает **два режима компиляции**, что является ключевым аргументом выбора языка для Flutter.

## JIT (Just-In-Time)
- Код компилируется **непосредственно перед использованием**
- Аналог: JavaScript + V8 в Chromium
- **Преимущества**: не зависит от архитектуры платформы, поддерживает **Hot Reload**
- **Недостатки**: компиляция в runtime может замедлять быстродействие
- Используется в **debug-режиме** Flutter

## AOT (Ahead-Of-Time)
- Весь код компилируется **заранее** в нативный бинарный файл
- Аналог: C++, Java (JVM bytecode → native)
- **Преимущества**: высокое быстродействие, native performance
- **Недостатки**: бинарник под одну целевую платформу
- Используется в **release-режиме** Flutter

## Как это работает в Flutter

| Режим | Компиляция | Назначение |
|-------|-----------|------------|
| Debug | JIT | Hot Reload, быстрая итерация |
| Release iOS | AOT | Production, native ARM код |
| Release Android | AOT / CoreJIT | Production |

## Snapshot-ы
В debug-режиме Flutter формирует **snapshots** — снимки состояния, которые переиспользуются при Hot Reload.

**Виды snapshot-ов:**
- **Script snapshot** — снимок скомпилированного кода
- **App snapshot** — снимок состояния приложения
- **Full snapshot** — полный снимок с библиотеками

## Сравнение с C++/Python
- Как **C++**: AOT компиляция даёт аналогичную производительность
- Как **Python**: JIT в debug-режиме позволяет интерактивную разработку
- В отличие от Python, Dart **статически типизирован** и компилируется в native code

## Ключевой аргумент для Flutter
> AOT компилирует Dart в эффективный native код → Flutter быстрый. JIT позволяет Hot Reload → быстрая итерация. Это уникальная комбинация.

## Источники
- *Flutter in Action*, гл. 1 §1.1 "Why does Flutter use Dart?"
- *Быстрый старт Flutter*, Урок 2 "Компиляция"

## См. также
- [[Dart VM Internals]]
- [[Flutter Architecture - Three Trees]]
