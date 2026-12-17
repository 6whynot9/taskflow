# TaskFlow

## О проекте
Учебный REST API сервис для управления проектами, задачами и комментариями на базе Flask и SQLite.

## Возможности
- Просмотр списка задач и полный CRUD для задач (`GET`, `POST`, `PUT`, `DELETE`)
- Управление проектами и комментариями к задачам
- Регистрация и вход пользователей с хешированием паролей (`bcrypt`)
- Единые JSON-обработчики ошибок и логирование

## Установка
```bash
git clone https://github.com/6whynot9/taskflow.git
cd taskflow
python -m venv venv
venv/Scripts/python.exe -m pip install -r requirements.txt
```

## Запуск
```bash
venv/Scripts/python.exe backend/app.py
```

## API
Краткий справочник работающих маршрутов: [docs/API.md](docs/API.md).

## CI
Автоматические проверки кода (`compileall` и `flake8`): [Actions](https://github.com/6whynot9/taskflow/actions).