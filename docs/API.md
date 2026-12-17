# API TaskFlow

| Метод | Адрес | Назначение |
|---|---|---|
| GET | `/tasks` | Список задач |
| POST | `/tasks` | Создать задачу |
| GET | `/tasks/<id>` | Получить задачу по id |
| PUT | `/tasks/<id>` | Обновить задачу |
| DELETE | `/tasks/<id>` | Удалить задачу |
| POST | `/projects` | Создать проект |
| GET | `/projects/<id>/tasks` | Задачи проекта |
| POST | `/tasks/<id>/comments` | Добавить комментарий |
| GET | `/tasks/<id>/comments` | Комментарии задачи |
| POST | `/auth/register` | Регистрация |
| POST | `/auth/login` | Вход |