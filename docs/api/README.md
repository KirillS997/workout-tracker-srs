# WorkoutTracker API Documentation

Документация API приложения «Трекер тренировок» (лабораторная работа №6 — тестирование API в Postman).

Бэкенда у приложения пока нет: прототип хранит данные в `localStorage` браузера. Поэтому API проверяется на **Postman Mock Server** — он возвращает заранее сохранённые ответы (Examples) из коллекции. Такой подход позволяет описать и протестировать все сценарии API до того, как написан сервер.

Запросы и ответы согласованы с предыдущими работами: поля совпадают с таблицами `Users`, `Workouts`, `Exercises`, `Muscle_Groups` из [схемы базы данных](../../database/schema.sql), а адреса — с [диаграммами последовательности](../behavior/README.md). На диаграммах адреса записаны с префиксом `/api`; здесь этот префикс считается частью `base_url`.

## Mock Server URL

`https://cdac05ed-2be4-491e-8db9-9a7f33283ab7.mock.pstmn.io`

| Параметр | Значение |
|---|---|
| Название | WorkoutTracker Mock Server |
| Коллекция | WorkoutTracker API |
| Доступ | публичный (ключ не нужен) |
| Задержка ответа | 500 мс (имитация сети) |

Проверить сервер можно прямо из браузера: [https://cdac05ed-2be4-491e-8db9-9a7f33283ab7.mock.pstmn.io/workouts?status=planned](https://cdac05ed-2be4-491e-8db9-9a7f33283ab7.mock.pstmn.io/workouts?status=planned).

## Endpoints

### Authentication

- `POST /auth/login` - авторизация пользователя, возвращает токен

### Workouts

- `GET /workouts` - получить тренировки (фильтр `status`: `planned`, `active`, `completed`)
- `POST /workouts` - создать тренировку
- `PATCH /workouts/?id=:id` - обновить название и дату тренировки
- `DELETE /workouts/?id=:id` - удалить тренировку

### Exercises

- `GET /exercises` - получить упражнения справочника (фильтр `muscle_group` — id группы мышц)

## Examples

Mock-сервер выбирает пример по методу, пути и значению query-параметра, поэтому один и тот же запрос возвращает разные ответы при разных параметрах. Тело запроса на выбор примера не влияет.

### Login

Тело запроса:

```json
{
  "username": "kirill_sayko",
  "password": "demo_password_123"
}
```

Name: Success - Login
URL: `{{base_url}}/auth/login?username=kirill_sayko`
Status: 200 OK

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.mock_workout_tracker_token",
  "user_id": 1,
  "username": "kirill_sayko",
  "message": "Login successful"
}
```

Name: Error - Invalid credentials
URL: `{{base_url}}/auth/login?username=unknown_user`
Status: 401 Unauthorized

```json
{
  "error": "Invalid credentials",
  "code": "AUTH_ERROR"
}
```

### Get All Workouts

Name: Success - With workouts
URL: `{{base_url}}/workouts?status=planned`
Status: 200 OK

```json
{
  "workouts": [
    {
      "id": 1,
      "name": "Ноги и плечи",
      "workout_date": "2026-12-12",
      "status": "planned",
      "started_at": null,
      "finished_at": null,
      "exercises_count": 3,
      "created_at": "2026-12-08T18:30:00Z"
    },
    {
      "id": 2,
      "name": "Грудь и трицепс",
      "workout_date": "2026-12-14",
      "status": "planned",
      "started_at": null,
      "finished_at": null,
      "exercises_count": 4,
      "created_at": "2026-12-09T09:15:00Z"
    }
  ]
}
```

Name: Success - Empty list
URL: `{{base_url}}/workouts?status=active`
Status: 200 OK

```json
{
  "workouts": []
}
```

Name: Error - Unknown status
URL: `{{base_url}}/workouts?status=archived`
Status: 400 Bad Request

```json
{
  "error": "Validation failed",
  "code": "VALIDATION_ERROR",
  "details": {
    "status": "Allowed values: planned, active, completed"
  }
}
```

### Create Workout

Тело запроса:

```json
{
  "name": "Legs",
  "workout_date": "2026-12-15",
  "exercise_ids": [9, 10, 13]
}
```

Name: Success - Workout created
URL: `{{base_url}}/workouts?name=Legs`
Status: 201 Created

```json
{
  "workout_id": 3,
  "message": "Workout created successfully",
  "created_at": "2026-12-10T10:00:00Z"
}
```

Name: Error - Validation failed
URL: `{{base_url}}/workouts?name=`
Status: 400 Bad Request

```json
{
  "error": "Validation failed",
  "code": "VALIDATION_ERROR",
  "details": {
    "name": "Name is required"
  }
}
```

Name: Error - Duplicate workout
URL: `{{base_url}}/workouts?name=Chest`
Status: 409 Conflict

```json
{
  "error": "Workout already exists",
  "code": "DUPLICATE_WORKOUT",
  "details": {
    "name": "Workout with this name is already planned for this date"
  }
}
```

### Update Workout

Тело запроса:

```json
{
  "name": "Ноги и плечи (тяжёлая)",
  "workout_date": "2026-12-13"
}
```

Name: Success - Workout updated
URL: `{{base_url}}/workouts/?id=1`
Status: 200 OK

```json
{
  "message": "Workout updated",
  "workout_id": 1,
  "updated_at": "2026-12-10T10:05:00Z"
}
```

Name: Error - Workout not found
URL: `{{base_url}}/workouts/?id=999`
Status: 404 Not Found

```json
{
  "error": "Workout not found",
  "code": "NOT_FOUND"
}
```

### Delete Workout

Name: Success - Workout deleted
URL: `{{base_url}}/workouts/?id=1`
Status: 200 OK

```json
{
  "message": "Workout deleted",
  "workout_id": 1
}
```

Name: Error - Workout not found
URL: `{{base_url}}/workouts/?id=999`
Status: 404 Not Found

```json
{
  "error": "Workout not found",
  "code": "NOT_FOUND"
}
```

### Get Exercises

Name: Success - Chest exercises
URL: `{{base_url}}/exercises?muscle_group=1`
Status: 200 OK

```json
{
  "exercises": [
    { "id": 1, "name": "Жим штанги лёжа", "muscle_group_id": 1, "muscle_group": "Грудь", "is_custom": false },
    { "id": 2, "name": "Жим гантелей на наклонной скамье", "muscle_group_id": 1, "muscle_group": "Грудь", "is_custom": false },
    { "id": 3, "name": "Отжимания на брусьях", "muscle_group_id": 1, "muscle_group": "Грудь", "is_custom": false },
    { "id": 4, "name": "Сведение рук в кроссовере", "muscle_group_id": 1, "muscle_group": "Грудь", "is_custom": false }
  ]
}
```

Name: Success - Back exercises
URL: `{{base_url}}/exercises?muscle_group=2`
Status: 200 OK

```json
{
  "exercises": [
    { "id": 5, "name": "Подтягивания", "muscle_group_id": 2, "muscle_group": "Спина", "is_custom": false },
    { "id": 6, "name": "Тяга штанги в наклоне", "muscle_group_id": 2, "muscle_group": "Спина", "is_custom": false },
    { "id": 7, "name": "Тяга верхнего блока", "muscle_group_id": 2, "muscle_group": "Спина", "is_custom": false },
    { "id": 8, "name": "Становая тяга", "muscle_group_id": 2, "muscle_group": "Спина", "is_custom": false },
    { "id": 23, "name": "Тяга гантели одной рукой", "muscle_group_id": 2, "muscle_group": "Спина", "is_custom": true }
  ]
}
```

Name: Error - Muscle group not found
URL: `{{base_url}}/exercises?muscle_group=99`
Status: 404 Not Found

```json
{
  "error": "Muscle group not found",
  "code": "NOT_FOUND"
}
```

## Сводка примеров

| Запрос | Параметр | Пример | Статус |
|---|---|---|---|
| Login | `username=kirill_sayko` | Success - Login | 200 |
| Login | `username=unknown_user` | Error - Invalid credentials | 401 |
| Get All Workouts | `status=planned` | Success - With workouts | 200 |
| Get All Workouts | `status=active` | Success - Empty list | 200 |
| Get All Workouts | `status=archived` | Error - Unknown status | 400 |
| Create Workout | `name=Legs` | Success - Workout created | 201 |
| Create Workout | `name=` | Error - Validation failed | 400 |
| Create Workout | `name=Chest` | Error - Duplicate workout | 409 |
| Update Workout | `id=1` | Success - Workout updated | 200 |
| Update Workout | `id=999` | Error - Workout not found | 404 |
| Delete Workout | `id=1` | Success - Workout deleted | 200 |
| Delete Workout | `id=999` | Error - Workout not found | 404 |
| Get Exercises | `muscle_group=1` | Success - Chest exercises | 200 |
| Get Exercises | `muscle_group=2` | Success - Back exercises | 200 |
| Get Exercises | `muscle_group=99` | Error - Muscle group not found | 404 |

## Environment

Окружение **WorkoutTracker Mock**:

| Переменная | Откуда берётся | Назначение |
|---|---|---|
| `base_url` | задаётся вручную | адрес mock-сервера, с него начинается URL каждого запроса |
| `auth_token` | сохраняет тест запроса Login | токен; подставляется в заголовок `Authorization: Bearer {{auth_token}}` остальных запросов |
| `user_id` | сохраняет тест запроса Login | id вошедшего пользователя |
| `workout_id` | сохраняет тест запроса Get All Workouts | id первой тренировки из списка |
| `created_workout_id` | сохраняет тест запроса Create Workout | id созданной тренировки |

## Tests

Тесты написаны на вкладке **Scripts → Post-response** каждого запроса и запускаются после получения ответа.

| Запрос | Что проверяется |
|---|---|
| Login | статус 200; `token` — строка, `user_id` — число, есть `username`; токен и id сохраняются в окружение |
| Get All Workouts | статус 200; `workouts` — массив; у каждой тренировки есть `id`, `name`, дата в формате `ГГГГ-ММ-ДД` и допустимый статус; id первой тренировки сохраняется в окружение |
| Create Workout | статус 201; `workout_id` — число, сообщение содержит `created`; id сохраняется в окружение |
| Update Workout | статус 200; сообщение содержит `updated`, `workout_id` — число |
| Delete Workout | статус 200; сообщение содержит `deleted`, `workout_id` — число |
| Get Exercises | статус 200; `exercises` — массив; каждое упражнение относится к группе мышц из параметра `muscle_group` |

Тесты описывают успешный сценарий. Если отправить запрос с параметром, который выбирает пример с ошибкой (например, `username=unknown_user`), тест статуса не пройдёт — так видно, что тесты действительно ловят неверный ответ.

## Как запустить

1. В Postman нажать **Import** и выбрать оба файла из папки [`postman/`](../../postman):
   - [`WorkoutTracker_API_Collection.json`](../../postman/WorkoutTracker_API_Collection.json) — коллекция (формат Collection v2.1);
   - [`WorkoutTracker_Mock_Environment.json`](../../postman/WorkoutTracker_Mock_Environment.json) — окружение.
2. В правом верхнем углу выбрать окружение **WorkoutTracker Mock**.
3. Открыть запрос, нажать **Send**, посмотреть ответ и вкладку **Test Results**.
4. Изменить значение query-параметра по таблице из раздела «Сводка примеров» и отправить запрос ещё раз.

Те же файлы приложены рядом с документацией: [`WorkoutTracker_API_Collection.json`](WorkoutTracker_API_Collection.json) и [`WorkoutTracker_Mock_Environment.json`](WorkoutTracker_Mock_Environment.json).

Всю коллекцию можно запустить одной командой через [Newman](https://github.com/postmanlabs/newman):

```bash
npx newman run postman/WorkoutTracker_API_Collection.json -e postman/WorkoutTracker_Mock_Environment.json
```

Результат прогона на mock-сервере: 6 запросов, 16 проверок, все пройдены.
