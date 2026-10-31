# Город профессий

Многопользовательская офлайн 3D-игра для профориентации школьников и студентов (Three.js, Node.js, локальная LLM). Один ноутбук — сервер, остальные — только браузер.

**Состояние (2026-10-31):** в репозитории подтверждён каркас S0, тег `cp0-skeleton`. Авторизации, игрового WebSocket и мира пока нет. `npm run verify` проходит. См. [[Current Work]], [[Roadmap]].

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
npm start               # http://localhost:3000, /health -> {"ok":true}
npm run verify          # тесты + сервер на случайном порту + /health
```

## Источники истины

`AGENTS.md` задаёт общие правила; `docs/PROJECT_CONTEXT.md` — исходные требования; `docs/lead-spec.md` — спецификация роли 2 и этапов S0–S4; исполняемые контракты находятся в `shared/`. Wiki объясняет текущее состояние и решения, но не заменяет код и контракты.

Удалённая Wiki пока не инициализирована. Стартовые материалы находятся в локальном клоне `../kidburg.wiki`; их публикация ожидает первой страницы на GitHub.
