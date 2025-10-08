 # FastAPI ToDo Приложение
 
 Это современное веб-приложение на базе FastAPI для управления задачами (ToDo). Проект использует архитектурный паттерн Repository Pattern и Unit of Work для чистой организации кода.
 
 ## 🚀 Возможности
 
 - **CRUD операции** для управления задачами
 - **Асинхронная работа** с базой данных PostgreSQL
 - **Миграции базы данных** с помощью Alembic
 - **Валидация данных** через Pydantic схемы
 - **Чистая архитектура** с разделением на слои
 - **Автоматическая документация API** через Swagger UI
 
 ## 📋 Структура проекта
 
 ```
 FastAPIProject8/
 ├── app/                          # Основное приложение
 │   ├── api/                      # API слой
 │   │   ├── endpoints/            # Эндпоинты API
 │   │   │   ├── todo.py          # Эндпоинты для задач
 │   │   │   └── __init__.py
 │   │   └── schemas/              # Pydantic схемы
 │   │       ├── todo.py          # Схемы для задач
 │   │       └── __init__.py
 │   ├── core/                     # Ядро приложения
 │   │   ├── config.py            # Конфигурация
 │   │   └── __init__.py
 │   ├── db/                       # Работа с базой данных
 │   │   ├── models.py            # SQLAlchemy модели
 │   │   ├── database.py          # Настройки БД
 │   │   └── __init__.py
 │   ├── repositories/             # Репозитории (Repository Pattern)
 │   │   ├── base_repository.py   # Базовый репозиторий
 │   │   ├── todo_repository.py   # Репозиторий задач
 │   │   └── __init__.py
 │   ├── services/                 # Бизнес-логика
 │   │   ├── todo_service.py      # Сервис задач
 │   │   └── __init__.py
 │   └── utils/                    # Утилиты
 │       ├── unitofwork.py        # Unit of Work паттерн
 │       └── __init__.py
 ├── alembic/                      # Миграции базы данных
 │   ├── versions/                 # Версии миграций
 │   ├── env.py                   # Конфигурация Alembic
 │   └── script.py.mako           # Шаблон миграций
 ├── main.py                       # Точка входа приложения
 ├── alembic.ini                   # Конфигурация Alembic
 ├── requirements.txt              # Зависимости проекта
 └── test_main.http               # HTTP тесты
 ```
 
 ## 🛠️ Технологический стек
 
 - **FastAPI** - Современный веб-фреймворк для Python
 - **SQLAlchemy** - ORM для работы с базой данных
 - **AsyncPG** - Асинхронный драйвер PostgreSQL
 - **Alembic** - Инструмент для миграций базы данных
 - **Pydantic** - Валидация данных и сериализация
 - **Uvicorn** - ASGI сервер
 
 ## 📦 Установка и настройка
 
 ### 1. Клонирование репозитория
 
 ```bash
 git clone <repository-url>
 cd FastAPIProject8
 ```
 
 ### 2. Создание виртуального окружения
 
 ```bash
 python -m venv venv
 # Для Windows
 venv\Scripts\activate
 # Для Linux/Mac
 source venv/bin/activate
 ```
 
 ### 3. Установка зависимостей
 
 ```bash
 pip install -r requirements.txt
 ```
 
 ### 4. Настройка переменных окружения
 
 Создайте файл `.env` в корне проекта:
 
 ```env
 DB_HOST=localhost
 DB_PORT=5432
 DB_USER=your_username
 DB_PASS=your_password
 DB_NAME=your_database
 ```
 
 ### 5. Настройка базы данных
 
 Убедитесь, что у вас установлен PostgreSQL. Создайте базу данных:
 
 ```sql
 CREATE DATABASE your_database;
 ```
 
 ### 6. Применение миграций
 
 ```bash
 # Инициализация Alembic (если еще не инициализирован)
 alembic init alembic
 
 # Создание миграции
 alembic revision --autogenerate -m "Initial migration"
 
 # Применение миграций
 alembic upgrade head
 ```
 
 ## 🚀 Запуск приложения
 
 ### Способ 1: Через Python
 
 ```bash
 python main.py
 ```
 
 ### Способ 2: Через Uvicorn
 
 ```bash
 uvicorn main:app --reload
 ```
 
 Приложение будет доступно по адресу: `http://localhost:8000`
 
 ## 📚 Документация API
 
 После запуска приложения доступны следующие эндпоинты:
 
 - **Swagger UI**: `http://localhost:8000/docs`
 - **ReDoc**: `http://localhost:8000/redoc`
 
 ## 🔌 API Эндпоинты
 
 ### Задачи (ToDo)
 
 #### Создать задачу
 ```http
 POST /todo/todos/
 Content-Type: application/json
 
 {
     "description": "Новая задача",
     "completed": false
 }
 ```
 
 #### Получить все задачи
 ```http
 GET /todo/todos/
 Accept: application/json
 ```
 
 #### Пример ответа
 ```json
 [
     {
         "id": 1,
         "description": "Новая задача",
         "completed": false,
         "created_at": "2024-01-01T12:00:00"
     }
 ]
 ```
 
 ## 🏗️ Архитектура
 
 ### Repository Pattern
 Проект использует паттерн Repository для абстрагирования доступа к данным:
 - `BaseRepository` - базовый класс с общими CRUD операциями
 - `ToDoRepository` - специфичный репозиторий для задач
 
 ### Unit of Work
 Паттерн Unit of Work обеспечивает управление транзакциями:
 - `IUnitOfWork` - интерфейс для Unit of Work
 - `UnitOfWork` - реализация с асинхронной сессией SQLAlchemy
 
 ### Слои приложения
 1. **API Layer** (`endpoints/`) - обработка HTTP запросов
 2. **Service Layer** (`services/`) - бизнес-логика
 3. **Repository Layer** (`repositories/`) - доступ к данным
 4. **Database Layer** (`db/`) - модели и настройки БД
 
 ## 🧪 Тестирование
 
 Для тестирования API можно использовать:
 - Встроенный Swagger UI
 - Файл `test_main.http` в IDE (например, PyCharm)
 - Postman или другие HTTP клиенты
 
 ## 📝 Модели данных
 
 ### ToDo
 - `id`: int (Primary Key)
 - `description`: str (Описание задачи)
 - `completed`: bool (Статус выполнения, по умолчанию false)
 - `created_at`: datetime (Дата создания)
 
 ## 🔧 Команды Alembic
 
 ```bash
 # Создать новую миграцию
 alembic revision --autogenerate -m "Описание миграции"
 
 # Применить миграции
 alembic upgrade head
 
 # Откатить миграцию
 alembic downgrade -1
 
 # Показать текущую версию
 alembic current
 
 # Показать историю миграций
 alembic history
 ```
 
 ## 🤝 Вклад в проект
 
 1. Fork проекта
 2. Создайте feature branch (`git checkout -b feature/AmazingFeature`)
 3. Commit ваши изменения (`git commit -m 'Add some AmazingFeature'`)
 4. Push в branch (`git push origin feature/AmazingFeature`)
 5. Откройте Pull Request
 
 