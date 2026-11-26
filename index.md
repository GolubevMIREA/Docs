
---
title: Документация
---

# Документация проекта 1 practice

Добро пожаловать на портал документации.

## Разделы

- [Наша команда](Our-team.html)
- [Предстоящие события](Предстоящие-события/)

# Примеры диаграмм Mermaid

## Блок-схема (Flowchart)

```mermaid
flowchart TD
    A[Старт] --> B{Вход выполнен?}
    B -->|Да| C[Показать главную]
    B -->|Нет| D[Показать вход]
    C --> E[Конец]
    D --> F[Ввод пользователя]
    F --> G{Вход успешен?}
    G -->|Да| A
    G -->|Нет| D
```

## Диаграмма последовательностей (Sequence Diagram)

```mermaid
sequenceDiagram
    participant U as Пользователь
    participant F as Фронтенд
    participant B as Бэкенд
    participant DB as БД

    U->>F: Запрос входа
    F->>B: Проверка пользователя
    B->>DB: Запрос данных пользователя
    DB-->>B: Возврат информации
    B-->>F: Результат проверки
    F-->>U: Ответ на вход
```

## Диаграмма Ганта (Gantt Chart)

```mermaid
gantt
    title Этапы проекта
    dateFormat YYYY-MM-DD
    axisFormat %d.%m

    section Планирование
    Анализ требований :a1, 2026-11-26, 3d
    Системное проектирование :a2, after a1, 4d

    section Разработка
    Фронтенд-разработка :b1, after a2, 7d
    Бэкенд-разработка :b2, after a2, 7d
    Проектирование базы данных :b3, after a2, 5d

    section Тестирование
    Фронтенд-тестирование :c1, after b1, 3d
    Бэкенд-тестирование :c2, after b2, 3d
    Тестирование базы данных :c3, after b3, 3d
    Интеграционное тестирование :c4, after c1 c2 c3, 4d

    section Развертывание
    Подготовка к деплою :d1, after c4, 2d
    Исправление ошибок :d2, after d1, 3d
    Продакшн :milestone, d3, after d2, 0d
    Мониторинг :d4, after d3, 5d
    Завершение проекта :milestone, after d4, 0d
```

## Источники

- [Документация по Mermaid](https://mermaid.js.org/)
- [Диаграммы в Markdown](https://www.markdownlang.com/ru/advanced/diagrams.html)
