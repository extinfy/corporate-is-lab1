# Corporate IS — Lab 1

## Описание проекта

Учебный проект по разработке корпоративных информационных систем.
Используются Django, PostgreSQL и Docker Compose.

## Запуск проекта

1. Запустить PostgreSQL:

docker compose up -d

2. Создать и активировать виртуальное окружение:

python -m venv venv
venv\Scripts\activate

3. Установить зависимости:

pip install django psycopg2-binary python-dotenv

4. Создать файл .env с настройками подключения к PostgreSQL.

5. Выполнить миграции:

python manage.py migrate

6. Запустить сервер:

python manage.py runserver

## Идея итоговой мини-ИС

Информационная система учёта сотрудников организации.
Система позволит хранить информацию о сотрудниках,
их должностях и датах приёма на работу.
В дальнейшем планируется добавить учёт отделов и
управление информацией о персонале.

## REST API

Для запуска API выполните:

```bash
python manage.py runserver```

Endpoints
- GET /api/employees/ — список сотрудников.
- GET /api/employees// — получение сотрудника.
- POST /api/employees/ — создание сотрудника.
- PATCH /api/employees// — обновление сотрудника.
- DELETE /api/employees// — удаление сотрудника.
- GET /api/departments/ — список отделов.
- GET /api/departments// — получение отдела.

Пример запроса, получение списка сотрудников:
GET http://127.0.0.1:8000/api/employees/