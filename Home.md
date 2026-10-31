# Город профессий

Многопользовательская офлайн 3D-игра для профориентации школьников и студентов (Three.js, Node.js, локальная LLM). Один ноутбук — сервер, остальные — только браузер.

**Состояние (2026-10-31):** серверные S1/S2 влиты через [PR #11](https://github.com/gregkorneev/kidburg/pull/11), клиентский MVP и сетевой preview пожарной части — через [PR #14](https://github.com/gregkorneev/kidburg/pull/14). `main` на `2324105`; `npm run build` успешен, `npm run verify` — 105/105 тестов и `/health` ok. Preview доступен по `/firefighter-preview.html`; второй физический компьютер ещё не проверяли. Не слитая в `main` ветка `codex/agent-ui-integration` объединяет вход по коду комнаты, серверный прогресс пожарной станции, мост NPC → локальная Ollama и интерфейс разговора с NPC (verify 196/196; проверено в браузере на одном компьютере). См. [[Current Work]], [[Roadmap]].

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

Для показа пожарной локации откройте `http://<адрес-сервера>:3000/firefighter-preview.html`. Каждому участнику нужен отдельный аккаунт. Прогресс задания пока хранится локально в браузере.

## Источники истины

`AGENTS.md` задаёт общие правила; `docs/PROJECT_CONTEXT.md` — исходные требования; `docs/lead-spec.md` — спецификация ролей и этапов; исполняемые контракты находятся в `shared/`. Wiki объясняет текущее состояние и решения, но не заменяет код и контракты.
