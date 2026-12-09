# GroupProject

REST API для управления учебными группами, построенное на [Laravel](https://laravel.com). Учебный командный проект.

![PHP](https://img.shields.io/badge/PHP-8.3+-777BB4?logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?logo=laravel&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

## О проекте

Приложение предоставляет API для работы с учебными группами (название, курс, специальность). На данный момент реализовано создание группы с валидацией входных данных.

**Особенности архитектуры:**

- Контроллеры остаются тонкими, бизнес-логика вынесена в сервисный слой (`app/Services`)
- Валидация вынесена в Form Request (`app/Http/Requests`)
- Для запросов к `/api/*` ошибки всегда возвращаются в формате JSON
- По умолчанию используется SQLite — не нужно ничего настраивать отдельно

## Технологии

| Компонент | Версия |
|-----------|--------|
| PHP | ^8.3 |
| Laravel | ^13.17 |
| Laravel Sanctum | ^4.0 |
| SQLite | по умолчанию |
| Vite + Tailwind CSS | ^8 / ^4 |
| PHPUnit | ^12.5 |

## Установка и запуск

### Требования

- PHP 8.3 или выше (с расширениями `pdo_sqlite`, `mbstring`, `openssl`)
- [Composer](https://getcomposer.org)
- Node.js и npm

### Быстрый старт

```bash
# 1. Клонировать репозиторий
git clone https://github.com/<ваш-логин>/GroupProject.git
cd GroupProject

# 2. Установить зависимости, создать .env, сгенерировать ключ,
#    выполнить миграции и собрать фронтенд
composer run setup

# 3. Запустить сервер разработки
composer run dev
```

Или пошагово, без скрипта `setup`:

```bash
composer install
cp .env.example .env
php artisan key:generate
touch database/database.sqlite
php artisan migrate
php artisan serve
```

После запуска приложение доступно по адресу <http://localhost:8000>.

## API

Базовый префикс: `/api`

### Создать группу

`POST /api/groups`

**Тело запроса (JSON):**

| Поле | Тип | Правила |
|------|-----|---------|
| `name` | string | обязательное, до 50 символов, уникальное |
| `course` | integer | обязательное, минимум 1 |
| `specialty` | string | обязательное, до 255 символов |

**Пример запроса:**

```bash
curl -X POST http://localhost:8000/api/groups \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{
    "name": "ИС-22",
    "course": 2,
    "specialty": "Информационные системы"
  }'
```

**Успешный ответ — `201 Created`:**

```json
{
  "message": "Группа успешно создана",
  "group": {
    "name": "ИС-22",
    "course": 2,
    "specialty": "Информационные системы",
    "updated_at": "2026-12-05T04:56:00.000000Z",
    "created_at": "2026-12-05T04:56:00.000000Z",
    "id": 1
  }
}
```

**Ошибка валидации — `422 Unprocessable Content`:**

```json
{
  "message": "Группа с таким названием уже существует.",
  "errors": {
    "name": ["Группа с таким названием уже существует."]
  }
}
```

## Структура проекта

```
app/
├── Http/
│   ├── Controllers/
│   │   └── GroupController.php      # Обработка HTTP-запросов
│   └── Requests/Group/
│       └── StoreRequest.php         # Валидация создания группы
├── Models/
│   └── Group.php                    # Eloquent-модель
└── Services/
    └── GroupService.php             # Бизнес-логика
database/migrations/                 # Миграции БД
routes/
├── api.php                          # API-маршруты
└── web.php                          # Веб-маршруты
tests/                               # Тесты
```

## Тестирование

```bash
composer test
```

## Планы по развитию

- [ ] Получение списка групп
- [ ] Просмотр, редактирование и удаление группы
- [ ] Студенты и привязка к группам
- [ ] Аутентификация через Laravel Sanctum
- [ ] Покрытие API тестами

## Команда

<!-- Замените на реальные данные участников -->

| Участник | Роль | GitHub |
|----------|------|--------|
| Имя Фамилия | Разработчик | [@username](https://github.com/username) |
| Имя Фамилия | Разработчик | [@username](https://github.com/username) |

## Лицензия

Проект распространяется под лицензией [MIT](https://opensource.org/licenses/MIT).
