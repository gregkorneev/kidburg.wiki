# Город профессий

Многопользовательская офлайн 3D-игра для профориентации школьников и студентов (Three.js, Node.js, локальная LLM). Один ноутбук — сервер, остальные — только браузер.

**Состояние (2026-10-31):** S1 и S2 роли 2 влиты в `main` через [PR #11](https://github.com/gregkorneev/kidburg/pull/11) (merge `50bd4eaf`). Проверка на `main`: 61/61 тест, `/health` ok. Закрыты Issues #1–#5; в S3 остаются #6 (мосты) и #7 (боты и smoke/load). Реальные LAN/offline сценарии отдельно не проверялись. См. [[Current Work]], [[Roadmap]].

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
