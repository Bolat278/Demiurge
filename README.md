# Demiurge

Образовательная платформа для школьников Казахстана (9–11 классы), вдохновлённая Khan Academy.

## Возможности

- **13 предметов** по школьной программе Казахстана
- **Двуязычный интерфейс** — казахский и русский
- **Система прогресса** — XP, уровни, streak, достижения
- **Личный кабинет** с аналитикой и рекомендациями
- **AI-репетитор** — чат, объяснение ошибок, генерация задач
- **Подготовка к ЕНТ** — тесты, практика, задания формата ЕНТ
- **Тёмная и светлая темы**
- **Адаптивный дизайн**

## Стек

| Слой | Технологии |
|------|-----------|
| Frontend | Next.js 16, TypeScript, Tailwind CSS, Framer Motion, Recharts |
| Backend | NestJS, Prisma, PostgreSQL |
| API | REST + GraphQL |
| Auth | JWT, Google OAuth, Email/Password |

## Быстрый старт

### 1. База данных

```bash
docker compose up -d
```

### 2. Backend

```bash
cd backend
cp .env.example .env
npm install
npm run prisma:generate
npm run prisma:migrate
npm run prisma:seed
npm run start:dev
```

API: http://localhost:4000/api  
GraphQL: http://localhost:4000/graphql

### 3. Frontend

```bash
cd frontend
npm install
npm run dev
```

Сайт: http://localhost:3000

### Или из корня

```bash
npm install
npm run dev
```

## Структура страниц

| Страница | Путь |
|----------|------|
| Главная | `/` |
| Предмет | `/subjects/[slug]` |
| Тема | `/topics/[id]` |
| Практика | `/practice/[topicId]` |
| Личный кабинет | `/dashboard` |
| Вход | `/auth/login` |
| Регистрация | `/auth/register` |

## API Endpoints

### Auth
- `POST /api/auth/register` — регистрация
- `POST /api/auth/login` — вход
- `POST /api/auth/google` — Google OAuth
- `GET /api/auth/me` — текущий пользователь

### Subjects & Topics
- `GET /api/subjects?grade=9` — список предметов
- `GET /api/subjects/:slug` — предмет с темами
- `GET /api/topics/:id` — тема с конспектом

### Exercises & Progress
- `GET /api/exercises/topic/:topicId` — задания
- `POST /api/exercises/:id/check` — проверка ответа
- `GET /api/progress` — прогресс пользователя

### AI
- `POST /api/ai/chat` — AI-репетитор
- `POST /api/ai/ent-plan` — план подготовки к ЕНТ

## Геймификация

- **XP** за темы и задания
- **Уровни**: Bronze → Silver → Gold → Demiurge Master
- **Streak** — серия дней обучения
- **Достижения** — «10 дней подряд», «100 задач решено»
- **Лидерборд** по классу

## Деплой

- Frontend: Vercel
- Backend: Render / Railway
- CI/CD: GitHub Actions (см. `.github/workflows`)
