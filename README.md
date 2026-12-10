# workout-tracker-srs

[![CI - Code Validation](https://github.com/KirillS997/workout-tracker-srs/actions/workflows/ci.yml/badge.svg)](https://github.com/KirillS997/workout-tracker-srs/actions/workflows/ci.yml)

Техническое задание, план проекта, прототип, проект базы данных, модели поведения и тесты API приложения «Трекер тренировок»: планирование тренировок, учёт подходов, повторений и весов.

## Приложение

Прототип написан на HTML, CSS и JavaScript, без сборки и сторонних библиотек.

Что умеет версия 1.0.0:

- создание тренировки с названием и датой, список тренировок по дате;
- изменение и удаление запланированной тренировки;
- запуск и отмена тренировки, активная тренировка показана в шапке страницы;
- справочник из 22 упражнений по 6 группам мышц;
- автоматическое сохранение данных в браузере (localStorage).

### Как запустить

1. Скачайте репозиторий: кнопка **Code → Download ZIP** или архив из [релиза v1.0.0](https://github.com/KirillS997/workout-tracker-srs/releases/tag/v1.0.0).
2. Распакуйте архив и откройте файл `index.html` в браузере.

### Файлы

| Файл | Назначение |
|---|---|
| `index.html` | Разметка страницы |
| `style.css` | Стили |
| `script.js` | Логика приложения |
| `.github/workflows/ci.yml` | Автоматическая проверка (GitHub Actions) |
| `database/` | SQL-скрипты базы данных и описание нормализации |
| `docs/database/` | Анализ предметной области и ER-диаграмма |
| `docs/use_case/` | Use Case диаграмма |
| `docs/behavior/` | Диаграммы последовательности и их описание |
| `postman/` | Коллекция и окружение Postman для тестирования API |
| `docs/api/` | Документация API |

## База данных

Спроектирована реляционная база данных для SQLite, приведённая к третьей нормальной форме. В ней 6 таблиц: пользователи, группы мышц, упражнения, тренировки, упражнения в составе тренировки и подходы.

![ER-диаграмма базы данных](docs/database/er_diagram.png)

| Файл | Содержимое |
|---|---|
| [`database/schema.sql`](database/schema.sql) | Создание таблиц, ограничения и индексы |
| [`database/seed_data.sql`](database/seed_data.sql) | Тестовые данные |
| [`database/normalization.md`](database/normalization.md) | Процесс нормализации до 3NF и проверочные запросы |
| [`docs/database/domain_analysis.md`](docs/database/domain_analysis.md) | Анализ предметной области: сущности, атрибуты, связи |
| [`docs/database/er_diagram.png`](docs/database/er_diagram.png), [`.svg`](docs/database/er_diagram.svg), [`.puml`](docs/database/er_diagram.puml) | ER-диаграмма и её исходник в PlantUML |

Как проверить скрипты: откройте [sqliteonline.com](https://sqliteonline.com/), выполните содержимое `schema.sql`, затем `seed_data.sql`.

Прототип пока хранит данные в браузере (localStorage). База данных — проект хранилища для следующих версий.

## Поведение системы

Поведение приложения описано Use Case диаграммой и четырьмя диаграммами последовательности. Подробное описание — в [`docs/behavior/README.md`](docs/behavior/README.md).

![Use Case диаграмма](docs/use_case/use_case_diagram.png)

| Диаграмма | Файлы |
|---|---|
| Use Case диаграмма | [PNG](docs/use_case/use_case_diagram.png), [SVG](docs/use_case/use_case_diagram.svg), [PlantUML](docs/use_case/use_case_diagram.puml) |
| Создание тренировки | [PNG](docs/behavior/sequence/create_workout_sequence.png), [SVG](docs/behavior/sequence/create_workout_sequence.svg), [PlantUML](docs/behavior/sequence/create_workout_sequence.puml) |
| Добавление и выполнение подхода | [PNG](docs/behavior/sequence/add_set_sequence.png), [SVG](docs/behavior/sequence/add_set_sequence.svg), [PlantUML](docs/behavior/sequence/add_set_sequence.puml) |
| Поиск и фильтрация упражнений | [PNG](docs/behavior/sequence/filter_exercises_sequence.png), [SVG](docs/behavior/sequence/filter_exercises_sequence.svg), [PlantUML](docs/behavior/sequence/filter_exercises_sequence.puml) |
| Тренировочный день | [PNG](docs/behavior/sequence/workout_session_sequence.png), [SVG](docs/behavior/sequence/workout_session_sequence.svg), [PlantUML](docs/behavior/sequence/workout_session_sequence.puml) |

Диаграммы последовательности описывают целевую архитектуру с сервером и базой данных. Прототип версии 1.0.0 работает целиком в браузере.

## Тестирование API

API приложения описано и проверено в Postman. Сервера у прототипа пока нет, поэтому запросы отправляются на mock-сервер Postman, который возвращает сохранённые примеры ответов. Подробное описание — в [`docs/api/README.md`](docs/api/README.md).

Адрес mock-сервера: `https://cdac05ed-2be4-491e-8db9-9a7f33283ab7.mock.pstmn.io` (пример запроса: [/workouts?status=planned](https://cdac05ed-2be4-491e-8db9-9a7f33283ab7.mock.pstmn.io/workouts?status=planned)).

| Что | Где |
|---|---|
| Коллекция: 3 папки, 6 запросов, 15 примеров ответов, тесты | [`postman/WorkoutTracker_API_Collection.json`](postman/WorkoutTracker_API_Collection.json) |
| Окружение с переменной `base_url` | [`postman/WorkoutTracker_Mock_Environment.json`](postman/WorkoutTracker_Mock_Environment.json) |
| Документация API | [`docs/api/README.md`](docs/api/README.md) |

Как проверить: в Postman нажмите **Import**, выберите оба файла из папки `postman/`, выберите окружение **WorkoutTracker Mock** и отправьте любой запрос.

## Лабораторная работа №1 — Требования

- [Техническое задание (Wiki)](https://github.com/KirillS997/workout-tracker-srs/wiki/Техническое-задание)

## Лабораторная работа №2 — Планирование проекта

- [План проекта и роли (Wiki)](https://github.com/KirillS997/workout-tracker-srs/wiki/План-проекта)
- [Диаграмма Ганта (Roadmap)](https://github.com/users/KirillS997/projects/1/views/2)
- [Беклог: 25 задач (Issues)](https://github.com/KirillS997/workout-tracker-srs/issues)
- [Вехи проекта (Milestones)](https://github.com/KirillS997/workout-tracker-srs/milestones)

## Лабораторная работа №3 — Реализация и контроль версий

- [Процесс разработки (Wiki)](https://github.com/KirillS997/workout-tracker-srs/wiki/Процесс-разработки)
- [Pull Requests](https://github.com/KirillS997/workout-tracker-srs/pulls?q=is%3Apr+is%3Aclosed)
- [Запуски CI (Actions)](https://github.com/KirillS997/workout-tracker-srs/actions)
- [Релиз v1.0.0](https://github.com/KirillS997/workout-tracker-srs/releases/tag/v1.0.0)

## Лабораторная работа №4 — Моделирование данных

- [Нормализация базы данных (Wiki)](https://github.com/KirillS997/workout-tracker-srs/wiki/normalization)
- [ER-диаграмма](docs/database/er_diagram.png)
- [DDL-скрипт schema.sql](database/schema.sql) и [тестовые данные seed_data.sql](database/seed_data.sql)
- [Pull Request с проектом базы данных](https://github.com/KirillS997/workout-tracker-srs/pull/32)

## Лабораторная работа №5 — Моделирование поведения

- [Моделирование поведения (Wiki)](https://github.com/KirillS997/workout-tracker-srs/wiki/Моделирование-поведения)
- [Описание диаграмм](docs/behavior/README.md)
- [Use Case диаграмма](docs/use_case/use_case_diagram.png)
- [Диаграммы последовательности](docs/behavior/sequence)
- [Pull Request с диаграммами](https://github.com/KirillS997/workout-tracker-srs/pull/33)

## Лабораторная работа №6 — Тестирование API

- [Тестирование API (Wiki)](https://github.com/KirillS997/workout-tracker-srs/wiki/Тестирование-API)
- [Документация API](docs/api/README.md)
- [Коллекция Postman](postman/WorkoutTracker_API_Collection.json) и [окружение](postman/WorkoutTracker_Mock_Environment.json)
- [Mock-сервер](https://cdac05ed-2be4-491e-8db9-9a7f33283ab7.mock.pstmn.io/workouts?status=planned)
- [Pull Request с коллекцией и документацией](https://github.com/KirillS997/workout-tracker-srs/pull/34)
