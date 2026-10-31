# Город профессий

Многопользовательская офлайн 3D-игра для профориентации школьников и студентов (Three.js, Node.js, локальная LLM). Один ноутбук — сервер, остальные — только браузер.

**Состояние (2026-11-01):** `main` на `11f7033` содержит графический overhaul города и пожарной части, переработку центральной площади и исправление авторизации пожарного preview. В работе ветка `codex/auth-hardening` с Argon2id, pepper, HMAC-сессиями и ограничением попыток входа; см. [[Current Work]]. Ветки `codex/city-plaza-graphics` и `codex/firefighter-preview-auth` слиты без squash двумя merge-коммитами `2bbef56` и `11f7033`; исходные коммиты сохранены. Итоговый `npm run verify` — 351/351; `/health` ok. Маруся зарегистрирована сервером для пожарной локации, но не отображается в чанках города. Подробности — [[Current Work]], [[Art Direction]] и [[Development Log]].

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
