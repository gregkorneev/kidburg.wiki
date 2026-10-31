# Testing

Встроенный `node:test`, без внешних фреймворков. `npm run verify` = тесты + запуск сервера на случайном порту + `/health`, лимит 30 с.

## Результаты (2026-10-31, коммит см. Development Log)
- `npm test`: 10 тестов (protocol, constants, server, wiki) — запуск выполнен, проходят.
- `npm run verify`: проходит за ≈0,3 с.
- `npm ci && npm start` + `curl localhost:3000/health` → `{"ok":true}` — проверено.

Не проверено: клонирование и запуск на других ноутбуках, `npm run build`, любые сетевые и визуальные сценарии (их ещё нет).
