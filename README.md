# ГУтв Заявки (`gutv_booker_event`)

Самостоятельный веб-сервис приёма и модерации заявок от студенческих организаций и советов обучающихся в студию «Губкинское телевидение» (**ГУтв**, `https://event.gutvbooker.ru`).

Сервис работает автономно со своей базой SQLite (без интеграции с `GUtv_backend_dotnet` и без Telegram-бота), повторяя визуальный стиль и модель профиля/сессий основного `gutv_booker`.

## Экосистема GUTV Booker

| Проект | Назначение | Адрес |
| --- | --- | --- |
| [**gutv_booker_event**](https://github.com/s1ash-cmd/gutv_booker_event) *(текущий)* | Портал заявок на съёмку мероприятий, видеоконтент и выезды | `https://event.gutvbooker.ru` |
| [**GUtv_backend_dotnet**](https://github.com/s1ash-cmd/GUtv_backend_dotnet) | GraphQL API, PostgreSQL и Telegram-бот бронирования техники | `https://gutvbooker.ru/graphql` |
| [**gutv_booker_ui**](https://github.com/s1ash-cmd/gutv_booker_ui) | Веб-интерфейс бронирования техники | `https://gutvbooker.ru` |
| [**gutv-server-dashboard**](https://github.com/s1ash-cmd/gutv-server-dashboard) | Приватный дашборд мониторинга сервера и бэкапов | `https://dashboard.gutvbooker.ru` |

## Основные возможности

- **Четыре типа заявок** с автоматической проверкой сроков (по МСК):
  - освещение мероприятия (не позднее чем за 14 дней);
  - создание видеоконтента (не позднее чем за 21 день до сдачи);
  - совмещённая заявка (проверяются оба срока);
  - выездная учёба (за 2 календарных месяца; перечень контента можно дополнить позже — до 1 месяца до выезда).
- **Модерация и статусы:** личный кабинет организации и панель администратора с пагинацией, поиском, фильтрами, комментариями и управлением пользователями.
- **Профиль и устройства:** данные представителя автоматически подставляются в новые заявки; поддерживаются загрузка аватара с кадрированием и управление сессиями на нескольких устройствах.
- **Правила и контакты:** встроенные разделы `/rules` и `/contacts`.

## Стек

- **Next.js 16** (App Router, `standalone`), **React 19**, **TypeScript**
- **SQLite** + **Prisma 7** (`better-sqlite3`)
- **Tailwind CSS 4**, **shadcn/ui**, **Zod**, **jose** (JWT), **sharp** / **Uppy**
- **Biome** (линтер/форматтер)

## Структура

```text
├── prisma/         # Схема SQLite и миграции
├── src/
│   ├── app/        # Страницы (main, auth, dashboard) и API Route Handlers (/api/*)
│   ├── components/ # Форма заявки, списки, профиль и UI-компоненты
│   ├── lib/        # Валидация сроков, авторизация, Prisma и клиенты API
│   └── services/   # Серверная бизнес-логика
├── tests/          # Юнит-, миграционные и интеграционные тесты
└── deploy/         # Конфиги systemd, Nginx, бэкап SQLite и скрипт деплоя
```

## Локальный запуск

Требуются **Node.js 22** и **npm**.

1. Установите зависимости:
   ```bash
   npm install
   ```
2. Создайте `.env`:
   ```env
   DATABASE_URL="file:./dev.db"
   JWT_SECRET="dev-secret-key-at-least-32-characters-long"
   JWT_ISSUER="http://localhost:3000"
   JWT_AUDIENCE="gutv-event"
   JWT_EXPIRE_MINUTES="15"
   ```
3. Запустите dev-сервер (Prisma Client и миграции применятся автоматически, адрес `http://localhost:3000`):
   ```bash
   npm run dev
   ```

## Проверки и деплой

```bash
npm run lint                         # проверка кода Biome
npx next typegen && npx tsc --noEmit # проверка типов
npm test                             # юнит- и миграционные тесты
npm run test:integration             # сборка и полный цикл API на временной SQLite
```

- **Деплой:** GitHub Actions проверяет код и при пуше в `master` собирает релиз на self-hosted раннере, делает онлайн-бэкап SQLite, применяет миграции Prisma, обновляет `gutv-event.service` (`127.0.0.1:3010` за Nginx) и проверяет `/api/health` с автооткатом при ошибке.
- **Дополнительная документация:** [deploy/README.md](deploy/README.md) (настройка сервера и деплоя), [SECURITY_AND_SYNC.md](SECURITY_AND_SYNC.md) (безопасность и синхронизация с `gutv_booker`).
