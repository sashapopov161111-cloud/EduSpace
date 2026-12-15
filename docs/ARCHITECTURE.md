# EduSpace — архитектура приложения

## 1. Общая схема

Планируется клиент-серверное приложение:

1. React-приложение отображает страницы и интерфейс.
2. Frontend обращается к backend через HTTP API.
3. Express обрабатывает запросы, проверяет пользователя и бизнес-правила.
4. PostgreSQL хранит пользователей, курсы, уроки и результаты.

Frontend не должен напрямую подключаться к PostgreSQL.

## 2. Технологический стек

### Frontend
- Vite — запуск и сборка проекта.
- React — интерфейс из компонентов.
- JavaScript — логика приложения.
- React Router — маршрутизация.
- CSS — оформление.
- Lucide React — иконки.

### Backend
- Node.js — среда выполнения.
- Express — HTTP API.
- PostgreSQL — реляционная база данных.

### Размещение
Возможный вариант: frontend на Vercel, backend и PostgreSQL на сервисе с поддержкой Node.js и базы данных, например Render. Конкретные настройки зависят от выбранного способа публикации.

## 3. Предлагаемая структура frontend

```text
client/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   ├── layouts/
│   ├── pages/
│   ├── features/
│   ├── data/
│   ├── services/
│   ├── hooks/
│   ├── utils/
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── package.json
└── vite.config.js
```

Назначение:
- `components` — повторно используемые UI-компоненты.
- `layouts` — общие оболочки страниц.
- `pages` — страницы маршрутов.
- `features` — функциональные блоки курсов, тестов и профиля.
- `services` — обращения к API.
- `hooks` — собственные React hooks.
- `utils` — вспомогательные функции.
- `data` — временные данные и константы, если нужны.

## 4. Предлагаемая структура backend

```text
server/
└── src/
    ├── config/
    ├── controllers/
    ├── middleware/
    ├── models/
    ├── routes/
    ├── services/
    └── app.js
```

- `routes` — описание API-маршрутов.
- `controllers` — обработка HTTP-запросов.
- `services` — бизнес-логика.
- `models` — работа с сущностями и базой данных.
- `middleware` — авторизация, проверка ролей и обработка ошибок.
- `config` — конфигурация и подключение к базе.

## 5. Предварительная модель данных

### users
- id
- name
- email
- password_hash
- role
- created_at

### courses
- id
- title
- description
- language
- level
- published
- created_at

### modules
- id
- course_id
- title
- position

### lessons
- id
- module_id
- title
- content
- position
- published

### tasks
- id
- lesson_id
- title
- description
- task_type
- expected_answer или данные проверки

### task_attempts
- id
- task_id
- user_id
- answer
- is_correct
- created_at

### quizzes
- id
- lesson_id или course_id
- title
- passing_score

### questions
- id
- quiz_id
- question_text
- options
- correct_answer (хранить и использовать только на сервере)

### quiz_attempts
- id
- quiz_id
- user_id
- score
- passed
- created_at

### enrollments
- id
- user_id
- course_id
- enrolled_at

### lesson_progress
- id
- user_id
- lesson_id
- status
- completed_at

### achievements
- id
- title
- description
- condition_key

### user_achievements
- id
- user_id
- achievement_id
- earned_at

### materials
- id
- title
- description
- resource_url
- category

Это предварительная схема. Типы данных, ограничения, индексы, связи и правила удаления нужно определить при проектировании миграций.

## 6. Предварительные frontend-маршруты

| Путь | Назначение |
|---|---|
| `/` | Главная |
| `/login` | Вход |
| `/register` | Регистрация |
| `/dashboard` | Кабинет ученика |
| `/courses` | Каталог курсов |
| `/courses/:courseId` | Страница курса |
| `/lessons/:lessonId` | Страница урока |
| `/tasks` | Практика |
| `/library` | Библиотека |
| `/achievements` | Достижения |
| `/profile` | Профиль |
| `/admin` | Админ-панель |

Защита маршрутов в React нужна для удобства интерфейса, но не заменяет серверную проверку прав.

## 7. Предварительные группы API

- `/api/auth` — регистрация, вход, выход и текущий пользователь.
- `/api/users` — профиль.
- `/api/courses` — каталог и детали курсов.
- `/api/modules` — модули.
- `/api/lessons` — уроки.
- `/api/tasks` — задания и отправка попыток.
- `/api/quizzes` — тесты и результаты.
- `/api/progress` — учебный прогресс.
- `/api/achievements` — достижения.
- `/api/admin` — административные операции.

Точные HTTP-методы и форматы запросов/ответов нужно описать при реализации API.

## 8. Безопасность и данные

- Использовать переменные окружения для секретов и строки подключения.
- Добавить файл `.env.example` без реальных паролей и токенов.
- Не коммитить `.env`, пароли и ключи.
- Хешировать пароли стойким алгоритмом.
- Валидировать все входные данные.
- Проверять роль и владельца ресурса на backend.
- Использовать параметризованные SQL-запросы или безопасный слой доступа к данным.
- Настроить обработку ошибок и логирование без утечки секретов.
- Ограничить частоту запросов авторизации.

## 9. Выполнение кода учеников

В MVP не запускать произвольный код ученика на backend. Если позднее появится онлайн-компилятор, запуск должен быть вынесен в отдельную изолированную инфраструктуру с ограничением времени, памяти, доступа к сети и файловой системе.

## 10. Конфигурация и публикация

Для локальной разработки frontend и backend запускаются отдельно. Для production:
- собрать frontend;
- настроить URL backend через переменные окружения;
- задать CORS только для нужного frontend-домена;
- подключить production PostgreSQL;
- применить миграции;
- проверить регистрацию, вход и основные сценарии;
- не публиковать секреты в репозитории.
