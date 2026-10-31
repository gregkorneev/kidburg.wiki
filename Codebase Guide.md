# Codebase Guide

| Путь | Роль | Содержимое сейчас |
|---|---|---|
| `server/index.js` | 2 | Fastify, `/health`, статика `dist/`, REST auth и игровой WebSocket |
| `server/db/` | 2 | SQLite схема и DAL |
| `server/net/` | 2 | WS-тикеты, протокол, позиции игроков, чанки и сохранение |
| `server/agents/` | 3 | точка подключения игровых агентов |
| `server/tasks/` | 4 | реестр задач; SG-06 handler в отдельной ветке, ещё не подключён к WebSocket |
| `client/engine/` | 1 | Three.js-клиент, API, сеть, чанки, игроки и ввод |
| `client/ui/` | 4 | регистрация/вход, восстановление сессии, выход и статус сети |
| `client/stations/firefighter/` | 1 | сцена, UI, локальная логика задания и сетевой preview |
| `client/index.html`, `client/firefighter-preview.html` | 1 | основная страница и отдельная preview-страница станции |
| `shared/` | 2 | общие константы, протокол, формат чанков и API агентов |
| `scripts/` | 2 | запуск, проверка, Wiki workflow |
| `tools/fixtures/` | 2 | генератор фикстур мира |
| `tests/` | 2 | тесты Node.js, запускаются `npm run verify` |
| `docs/` | 2 | контекст проекта, lead spec и контракты |

Точки входа: `npm start` → `scripts/start.mjs` → `server/index.js`; `npm run build` собирает обе страницы в `dist/`, который раздаёт сервер. Для первого запуска сгенерируйте мир (`npm run world:fixtures`), соберите проект и запустите сервер; он печатает адреса localhost и LAN. Проверки: `npm run verify`. Другие scripts см. в `package.json` и [[Current Work]]. Владельцы папок: `.github/CODEOWNERS`.
