# Город профессий

Многопользовательская офлайн 3D-игра для профориентации школьников и студентов (Three.js, Node.js, локальная LLM). Один ноутбук — сервер, остальные — только браузер.

**Состояние (2026-10-31):** `main` на `f2a3fc4` включает серверные S1/S2, клиентский MVP и сетевой preview пожарной локации, вход по имени и коду комнаты, SQLite-прогресс пожарного задания, серверный мост `npc_talk` к локальной Ollama и автоподстановку кода на компьютере сервера. `npm run build` успешен, `npm run verify` — 192/192 теста, `/health` ok. Интерфейс разговора в игре находится в отдельной ветке `codex/agent-ui-integration`; четыре окна, шланг и анимация из `station/gameplay` ещё не интегрированы. См. [[Current Work]], [[Roadmap]].

## Быстрые ссылки

- Начало работы агента: [[Wiki Workflow]], [[Agent Handoff]]
- Что и где лежит: [[Codebase Guide]], [[Architecture]]
- Что строим: [[Project Vision]], [[Requirements]]
- Решения и история: [[Architecture Decisions]], [[Development Log]], [[Known Issues]]
- Сеть и хранение: [[Networking]], [[World Streaming]], [[Database]], [[NPC and AI]]
- Стиль и качество: [[Art Direction]], [[Testing]]

## Запуск

```sh
npm ci
npm run world:fixtures  # создать локальные фикстуры мира при первом запуске
npm run build           # собрать основной клиент и пожарный preview
npm start               # печатает localhost и адреса LAN; /health -> {"ok":true}
npm run verify          # тесты + сервер на случайном порту + /health
```

Для показа пожарной локации откройте `http://<адрес-сервера>:3000/firefighter-preview.html`. Каждому участнику нужен отдельный аккаунт. Прогресс задания пожарной станции хранится на сервере в SQLite.

## Источники истины

`AGENTS.md` задаёт общие правила; `docs/PROJECT_CONTEXT.md` — исходные требования; `docs/lead-spec.md` — спецификация ролей и этапов; исполняемые контракты находятся в `shared/`. Wiki объясняет текущее состояние и решения, но не заменяет код и контракты.
