# Город профессий

Многопользовательская офлайн 3D-игра для профориентации школьников и студентов (Three.js, Node.js, локальная LLM). Один ноутбук — сервер, остальные — только браузер.

**Состояние (2026-10-31):** S0-каркас находится в `main` (`cp0-skeleton`). Реализация S1 роли 2 проверена и опубликована отдельной веткой `r2/s1-codex-session` (44/44 теста, `/health` ok), но пока не интегрирована в `r2/server-integration` или `main`. Остались вопросы о фикстурах мира и smoke-клиенте. См. [[Current Work]], [[Roadmap]].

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

`AGENTS.md` задаёт общие правила; `docs/PROJECT_CONTEXT.md` — исходные требования; `docs/lead-spec.md` — спецификация ролей и этапов; исполняемые контракты находятся в `shared/`. Wiki объясняет текущее состояние и решения, но не заменяет код и контракты.
