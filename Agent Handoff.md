# Agent Handoff

Обновлено: 2026-10-31 (Codex, оркестрация).

**Перед началом:** прочитай `AGENTS.md`, `CLAUDE.md`, `docs/PROJECT_CONTEXT.md`, `docs/lead-spec.md`, [[Wiki Workflow]] и [[Current Work]]. Проверь актуальность Wiki и состояние Git перед изменениями.

**Текущая база:** `main` на merge-коммите PR #14 `2324105e7e8ce4ec6658e5994e3b26ef0e8831f0`. Включает серверные S1/S2 из PR #11, клиентский MVP, авторизацию и сетевой preview пожарной локации. `npm run build` успешно; `npm run verify` — 105/105 и `/health` ok. #1–#5 и #12 закрыты.

**Оставшаяся работа роли 2:** продолжать в общей ветке `r2/server-integration`, начиная с #6 (мосты к агентам/задачам/чату), затем #7 (боты и smoke/load). Issue #8 остаётся открытым. При интеграции SG-06 подключить опубликованный обработчик из `station/gameplay` к WebSocket с авторитетными userId/позициями и `task_state`.

**Известное ограничение проверки:** localhost и LAN-IP проверены на одном компьютере; второй компьютер и офлайн-сценарий отдельно не проверялись. Не описывай их как подтверждённые. Для первого запуска открой `/firefighter-preview.html`; прогресс станции пока локальный.

**Другие роли:** Issue #10 назначен `kseniyastegantseva`; в текущем запросе подтверждено разрешение тимлида на компоненты станции. SG-06 добавил изолированный SQLite обработчик в `server/tasks/firefighter_station_v1.js`; коммит `d25b5134a6f0b8bb9e4f160629b80607856a9bed` опубликован в `station/gameplay`. Для сквозного запуска нужен владелец роли 2: dispatch `task_answer` в `server/net/game.js`, передача авторизованного userId и серверной позиции, согласованные мировые точки станции и ответ `task_state`. Не менять `shared/`, `server/net/` или `server/db/` этой ролью.

**Рабочий порядок:** Codex координирует, для сложных задач выдаёт Claude Code готовый промпт и указывает модель/уровень рассуждений, затем проверяет фактический diff и тесты. Работай только внутри `/Users/korneev/Desktop/kidburg`; не создавай worktree или каталоги за его пределами. Перед коммитом кода запускай `npm run verify`; обычные коммиты и push разрешены владельцем.

## Handoff SG-06 — станция «Пожарный»

- Спецификация: `content/firefighter/FIREFIGHTER_STATION.md`. Серверный адаптер и тесты: `server/tasks/firefighter_station_v1.js` и `server/tasks/firefighter_station_v1.test.js`.
- Обработчик повторно использует чистый автомат из клиентского `state.js`, вызывает SQLite `getTaskProgress` / `saveTaskProgress`, игнорирует клиентские `state`, `done`, `progress` и координаты.
- Позиция игрока и точки интеракций обязательны отдельными аргументами доверенного серверного контекста. Мировые координаты не определены; без них действие отклоняется.
- Не подключено к WebSocket: `server/net/game.js` оставляет `task_answer` необработанным. Согласовать с владельцем роли 2 сигнатуру вызова обработчика с `conn.player.id` и `conn.player.{x,y,z}`, выдачу `task_state`, точки объектов/радиусы и безопасную валидацию попаданий.
- Проверки исходного SG-06: станционные и клиентские unit-тесты 12/12, `npm run verify` 73/73. Теперь `client/index.html` добавлен и обе страницы входят в общий Vite build; station handler всё ещё не подключён к WebSocket.


## Handoff клиента и LAN preview

- PR #14: https://github.com/gregkorneev/kidburg/pull/14, влит в `main` (`2324105`). Preview: `client/firefighter-preview.html`; сетевой адаптер: `client/stations/firefighter/network.js`; сборка раздаётся сервером из `dist/`.
- Запуск: `npm ci`, `npm run world:fixtures`, `npm run build`, `npm start`; открыть напечатанный LAN-адрес с `/firefighter-preview.html`. У каждого игрока должен быть отдельный аккаунт.
- Preview отправляет позиции и показывает удалённых игроков; игровые действия и прогресс станции остаются локальными до интеграции SG-06.
- Ветка `codex/lan-fire-demo` удалена после merge. Сохранять активные ветки `r2/server-integration`, `station/gameplay`, `gameplay/world-logic`, `r1/central-city`.
