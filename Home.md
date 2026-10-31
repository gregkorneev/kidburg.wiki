# Город профессий

Многопользовательская офлайн 3D-игра для профориентации школьников и студентов (Three.js, Node.js, локальная LLM). Один ноутбук — сервер, остальные — только браузер.

**Состояние (2026-10-31):** выполнен этап S0 (каркас, тег `cp0-skeleton`). Игровой функциональности пока нет: ни авторизации, ни WebSocket, ни мира. Подробно: [[Current Work]], [[Roadmap]].

## Быстрые ссылки
- Начало работы агента: [[Wiki Workflow]], [[Agent Handoff]]
- Что и где лежит: [[Codebase Guide]], [[Architecture]]
- Что строим: [[Project Vision]], [[Requirements]]
- Решения и история: [[Architecture Decisions]], [[Development Log]], [[Known Issues]]

## Запуск (факт на S0)
```
npm ci && npm start     # http://localhost:3000, /health -> {"ok":true}
npm run verify          # тесты + сервер на случайном порту + /health
```
