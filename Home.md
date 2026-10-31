# Город профессий

Многопользовательская офлайн 3D-игра для профориентации школьников и студентов (Three.js, Node.js, локальная LLM). Один ноутбук — сервер, остальные — только браузер.

**Состояние (2026-10-31):** `main` на `c51881d` включает вход по имени и коду комнаты, серверный SQLite-прогресс, мост NPC к локальной Ollama и клиентский диалог с NPC. `npm run verify` — 209/209 тестов, `/health` ok; `npm run build` успешен с предупреждением Vite о крупном клиентском JS-чанке. Сквозной разговор с Терапевтом проверен в браузере на сервере с `Qwen3:latest`. Общий чат игроков не реализован; окна, шланг и экипировка из `station/gameplay` интегрированы с серверным состоянием в ветке `codex/station-location-integration` (`7c77427`), в `main` не слиты. См. [[Current Work]], [[Roadmap]].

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
