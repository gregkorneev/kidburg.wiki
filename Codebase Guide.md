# Codebase Guide

| Путь | Роль | Содержимое сейчас |
|---|---|---|
| `server/index.js` | 2 | Fastify, `/health`, раздача `dist/`, вызов `registerAgents`/`registerTasks`; экспорт `buildApp`, `startServer` |
| `server/db/schema.sql` | 2 | схема SQLite (кода доступа ещё нет) |
| `server/net/` | 2 | пусто (S1) |
| `server/agents/index.js` | 3 | заглушка: `registerAgents`, `reply()` с эхо по словам |
| `server/tasks/index.js` | 4 | заглушка `registerTasks` |
| `client/main.js` | 1 | заглушка (строка в консоль) |
| `client/ui/index.js` | 4 | заглушка `mountUI(api)` |
| `shared/` | 2 | `constants.js`, `protocol.js`, `chunk-format.md`, `agent-api.md` |
| `scripts/` | 2 | `start.mjs` (минимальный), `verify.mjs`, `wiki.mjs` |
| `tests/` | 2 | тесты на `node:test` |
| `.githooks/pre-push` | 2 | запускает `npm run verify` |
| `docs/` | 2 | `PROJECT_CONTEXT.md`, `lead-spec.md`, `CONTRACT_CHANGES.md` |
| `tools/*`, `content/`, `assets/` | 1–4 | пусто (`.gitkeep`) |

Точки входа: `npm start` → `scripts/start.mjs` → `server/index.js`. Скрипты: см. `package.json`; те, чьи файлы ещё не написаны (`check:offline`, `world:*`, `bots`, `agent-chat`), пока не работают. Владельцы папок: `.github/CODEOWNERS` (логины-заглушки `@role1..@role4`).
