---
title: Документация
---

# Документация проекта 1 practice

Добро пожаловать на портал документации.

## Разделы

- [Наша команда](Our-team.md)
- [Предстоящие события](Предстоящие-события/)


# Пример с Mermaid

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

[16](https://www.markdownlang.com/ru/advanced/diagrams.html)

## Диаграмма последовательностей (Sequence Diagram)

```mermaid
sequenceDiagram
participant Пользователь
participant Фронтенд
participant Бэкенд
participant БД

Пользователь->>Фронтенд: Запрос входа
Фронтенд->>Бэкенд: Проверка пользователя
Бэкенд->>БД: Запрос данных пользователя
БД-->>Бэкенд: Возврат информации
Бэкенд-->>Фронтенд: Результат проверки
Фронтенд-->>Пользователь: Ответ на вход
```

[7](https://www.markdownlang.com/advanced/diagrams.html)

## Диаграмма Ганта (Gantt Chart)

```mermaid
gantt
    title Этапы проекта

    Start --> Analysis: Анализ требований
    Analysis --> Design: Системное проектирование
    Design --> Dev: Разработка
    Dev --> Frontend: Фронтенд-разработка
    Dev --> Backend: Бэкенд-разработка
    Dev --> Database: Проектирование базы данных
    Frontend --> FrontTest: Фронтенд-тестирование
    Backend --> BackTest: Бэкенд-тестирование
    Database --> DataTest: Тестирование базы данных
    FrontTest --> Integration: Интеграционное тестирование
    BackTest --> Integration: Интеграционное тестирование
    DataTest --> Integration: Интеграционное тестирование
    Integration --> Deploy: Подготовка к деплою
    Deploy -->|Успех| Production: Продакшн
    Deploy -->|Ошибка| Bug: Исправление ошибок
    Bug --> Integration
    Deploy --> Monitor: Мониторинг
    Monitor --> End: Завершение проекта
```
