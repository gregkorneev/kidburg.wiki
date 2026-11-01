# Город профессий

Многопользовательская офлайн 3D-игра для профориентации школьников и студентов (Three.js, Node.js, локальная LLM). Один ноутбук — сервер, остальные — только браузер.

**Состояние (2026-11-01):** `main` на `f6ec59c` включает станцию «Флорист», исправление коллизий у цветочной лавки, экран входа 50/50, обновлённую систему персонажей и мини-карту площади. `npm run verify` — 402/402; `npm run build` успешно. Сервер запущен из `main` на коде `f6ec59c`, комната `RHSJ`; `/health` ok. Подробности — [[Current Work]], [[Florist Preview]] и [[Development Log]].

## Быстрые ссылки

- Начало работы агента: [[Wiki Workflow]], [[Agent Handoff]]
- Что и где лежит: [[Codebase Guide]], [[Architecture]]
- Что строим: [[Project Vision]], [[Requirements]]
- Решения и история: [[Architecture Decisions]], [[Development Log]], [[Known Issues]]
- Сеть и хранение: [[Networking]], [[World Streaming]], [[Database]], [[NPC and AI]]
- Стиль и качество: [[Art Direction]], [[Testing]]
- Локальный прототип новой станции: [[Florist Preview]]

## Запуск

```sh
npm ci
npm run world:build    # создать данные центрального города при первом запуске
npm run build           # собрать основной клиент и пожарный preview
npm start               # печатает localhost и адреса LAN; /health -> {"ok":true}
npm run verify          # тесты + сервер на случайном порту + /health
```

Для показа пожарной локации откройте `http://<адрес-сервера>:3000/firefighter-preview.html`. Каждому участнику нужен отдельный аккаунт. Прогресс задания пожарной станции хранится на сервере в SQLite.

## Источники истины

`AGENTS.md` задаёт общие правила; `docs/PROJECT_CONTEXT.md` — исходные требования; `docs/lead-spec.md` — спецификация ролей и этапов; исполняемые контракты находятся в `shared/`. Wiki объясняет текущее состояние и решения, но не заменяет код и контракты.
