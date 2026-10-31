# Agent Handoff

**Катушка пожарного, 2026-10-31:** `station/gameplay` на `1b99451`. Спираль катушки, касательный сход и сегменты рукава — `client/stations/firefighter/scene.js`, расчёт вращения — `reel-motion.js`. Целевые тесты 9/9, verify 79/79, Vite HTTP 200. Визуально движение катушки и рукава при удалении, возвращении и поворотах ещё нужно проверить вручную; в предыдущих попытках управление браузером было недоступно.

**Рукав превью, 2026-10-31:** в `station/gameplay` опубликован `0f6573b`. `scene.js` соединяет катушку и ствол инстансированными сегментами кривой, `hose-length.js` ограничивает удаление; предыдущие незакоммиченные изменения формы и линии безопасности включены. Целевые тесты 8/8, verify 78/78. Ручной проход формы, струи, линии и всех окон необходим; визуальная проверка движения рукава не подтверждена. Сборка этой ветки не проходит из-за отсутствующего `client/index.html`.

**Превью пожарного, 2026-10-31:** `station/gameplay` на `c59f1da`. Четыре окна и их локальное состояние находятся в `client/stations/firefighter/preview-state.js`; исходный `state.js`, импортируемый сервером, сохранён. Струя и наведение находятся в `scene.js`. Verify 76/76; страница Vite открылась, но полный проход в браузере не подтверждён. В этой ветке `npm run build` падает из-за отсутствующего `client/index.html`; интеграция с main и повторная проверка необходимы.

Обновлено: 2026-10-31 (Codex, оркестрация).

**Интеграционная ветка с UI разговора (Claude Code, 2026-10-31):** `codex/agent-ui-integration` (`fcd4885`, не слита) = готовая интеграция `59cdeaf` (вход по коду + прогресс станции + мост `npc_talk`) + UI разговора. Запуск: `npm ci`, `npm run world:fixtures` (в мире появляется NPC `marusya`), `npm run build`, `OLLAMA_MODEL=<имя из ollama list> npm start`, ввести имя и код комнаты. Основной клиент: `E` у NPC. Preview: `E` у Маруси → «Поговорить свободно». Код: `client/ui/npc-chat-core.js` (логика, тесты в `client/ui/npc-chat-core.test.js`), `npc-chat.js` (DOM), `tests/agent-ui-flow.test.js` (весь путь на реальном сервере). Рабочая копия: `.claude/worktrees/agent-ui-integration` (основной каталог занят другой работой). `server/agents/` правил не роль 3 — нужна их проверка. Не проверено: второй физический компьютер, Chrome/Safari вне встроенного браузера, недоступная Ollama в браузере (только автотест).

**Код комнаты на экране владельца (Claude Code, 2026-10-31):** `codex/integrate-room-login-firefighter` (`f2a3fc4`, не слита). `GET /api/local-room` → `{room}` только если TCP-адрес клиента — loopback или собственный адрес интерфейса сервера (плюс проверки `Host`/`Origin`/`Sec-Fetch-Site`), иначе 404; `X-Forwarded-For` не учитывается; за обратным прокси на этом же компьютере endpoint небезопасен. Это не авторизация: `/api/join` всегда проверяет код. Клиент: `api.auth.localRoom()`. `codex/agent-ui-integration` (`fcd4885`) построена на `59cdeaf` без этого коммита — при сборке слить `f2a3fc4`, конфликт ожидается в `client/ui/index.js`.

**Перед началом:** прочитай `AGENTS.md`, `CLAUDE.md`, `docs/PROJECT_CONTEXT.md`, `docs/lead-spec.md`, [[Wiki Workflow]] и [[Current Work]]. Проверь актуальность Wiki и состояние Git перед изменениями.

**Текущая база:** `main` на merge-коммите PR #14 `2324105e7e8ce4ec6658e5994e3b26ef0e8831f0`. Включает серверные S1/S2 из PR #11, клиентский MVP, авторизацию и сетевой preview пожарной локации. `npm run build` успешно; `npm run verify` — 105/105 и `/health` ok. #1–#5 и #12 закрыты.

**Оставшаяся работа роли 2:** продолжать в общей ветке `r2/server-integration`, начиная с #6 (мосты к агентам/задачам/чату), затем #7 (боты и smoke/load). Issue #8 остаётся открытым. При интеграции SG-06 подключить опубликованный обработчик из `station/gameplay` к WebSocket с авторитетными userId/позициями и `task_state`.

**Мост NPC → Ollama (2026-10-31):** в `r2/server-integration` (`2cfda7c`, не в `main`) готов `npc_talk` → поток `agent_*` через локальную Ollama; verify 134/134. Для запуска: `ollama list`, `OLLAMA_MODEL=<имя> npm start` (загрузка при отсутствии: `ollama pull qwen3:8b`). Код в `server/agents/` написан по прямому заданию Codex — роль 3 должна проверить. Память: `agent_memory.turns = [{role, text}]`. Осталось из #6: `chat`, `task_answer`. Основной каталог репозитория может быть занят другим агентом — смотри `git worktree list`; моя копия: `.claude/worktrees/ollama-bridge`.

**Известное ограничение проверки:** localhost и LAN-IP проверены на одном компьютере; второй компьютер и офлайн-сценарий отдельно не проверялись. Не описывай их как подтверждённые. Для первого запуска открой `/firefighter-preview.html`; прогресс станции пока локальный.

**Другие роли:** Issue #10 назначен `kseniyastegantseva`; в текущем запросе подтверждено разрешение тимлида на компоненты станции. SG-06 добавил изолированный SQLite обработчик в `server/tasks/firefighter_station_v1.js`; коммит `d25b5134a6f0b8bb9e4f160629b80607856a9bed` опубликован в `station/gameplay`. Для сквозного запуска нужен владелец роли 2: dispatch `task_answer` в `server/net/game.js`, передача авторизованного userId и серверной позиции, согласованные мировые точки станции и ответ `task_state`. Не менять `shared/`, `server/net/` или `server/db/` этой ролью.

**Рабочий порядок:** Codex координирует, для сложных задач выдаёт Claude Code готовый промпт и указывает модель/уровень рассуждений, затем проверяет фактический diff и тесты. Работай только внутри `/Users/korneev/Desktop/kidburg`; не создавай worktree или каталоги за его пределами. Перед коммитом кода запускай `npm run verify`; обычные коммиты и push разрешены владельцем.

## Handoff SG-06 — станция «Пожарный»

- Спецификация: `content/firefighter/FIREFIGHTER_STATION.md`. Реализация и тесты: server/tasks/firefighter_station_v1.js, server/tasks/firefighter_station_v1.test.js, server/tasks/index.js, server/tasks/index.test.js.
- registerTasks(app,ctx) регистрирует app.taskHandlers.handle/getState; dispatcher вызывает SQLite DAL, принимает авторизованный userId, payload и отдельный serverContext. Из payload читается только action.
- getState и action resume восстанавливают состояние из SQLite; прогресс двух игроков изолирован. Клиентские state/done/progress/coords не принимаются.
- fire_hit требует близости к hose point, направления на target в пределах 0.35 rad и cooldown 160 ms. conn.player.ry пока приходит из клиентского pos и не валидируется по скорости поворота.
- Коммит 9075587c14dcc2c415b1a48d62e94bca453bae88 опубликован в station/gameplay; npm run verify — 75/75, целевые тесты — 14/14; preview HTTP 200.
- WebSocket не подключён: server/net/game.js оставляет task_answer необработанным. Точка app.taskHandlers.handle/getState и вопрос heading/world points отправлены владельцу роли 2 в [Issue #6, комментарий](https://github.com/gregkorneev/kidburg/issues/6#issuecomment-6543265588); ответа пока нет. Встроенный в main LAN preview от PR #14 остаётся работающим, прогресс станции пока локальный.


## Handoff: интеграционная ветка

- `codex/integrate-room-login-firefighter` (`8299960`, `59cdeaf`, не слита) = `codex/lan-room-login` + `codex/firefighter-db-progress` + `r2/server-integration` (`npc_talk`). Если принимать всё сразу — сливай её вместо трёх отдельных; отдельные ветки при этом остаются как есть. verify 179/179.
- Не включено: `station/gameplay` `c59f1da` («четыре окна» в preview) — конфликтует с `preview.js`/`scene.js` и серверным заданием, нужна отдельная сборка.
- Тесты, которым нужен вход, используют `join` из `tests/helpers.js`; после закрытия сокета имя освобождается чуть позже — повторный `join` ждёт.

## Handoff: прогресс пожарной станции в SQLite

- Ветка `codex/firefighter-db-progress` (`68fcce5`, `674229d`; от `main` `2324105`, не слита). Закрывает вопросы выше про dispatch `task_answer`, `userId`, позицию и мировые точки: точки и преобразование — `client/stations/firefighter/layout.js`; обработчик — `server/tasks/firefighter_station_v1.js` (переписан под `main`, не копия `station/gameplay`; допуск взгляда 0,45 рад, пауза 120 мс, рукав ≤7 м от стойки); `server/net/game.js` вызывает `app.taskHandlers.handle(userId, taskId, payload, {position, yaw})` и шлёт `task_state` после `welcome`.
- Клиент больше не держит локальный автомат: `tasks.js` отправляет только `action` и ждёт подтверждения. Формат `task_state.state` — `docs/PROJECT_CONTEXT.md`.
- Ограничение: `ry` из `pos` присылает клиент, повороты сервер не проверяет. При слиянии с `station/gameplay` взять оттуда только остальное содержимое; `server/tasks/index.js` и обработчик там устарели. Ветка конфликтует по `server/net/game.js` с мостом `npc_talk` (`r2/server-integration`) и входом по коду (`codex/lan-room-login`): правки в разных местах, но слияние потребует ручной сборки.

## Handoff: вход по коду комнаты

- Ветка `codex/lan-room-login` (`07678d9`, не слита). Сервер печатает «Код комнаты: XXXX» (новый при каждом запуске); игрок вводит имя и код. `POST /api/join {name, room}` → токен → тикет → сокет. После слияния пароль не нужен.
- `/api/register` и `/api/login` выключены флагом `passwordAuth` (по умолчанию выключен). Сессии очищаются при старте сервера (`db.clearSessions`).
- Фраза ниже «у каждого игрока должен быть отдельный аккаунт» после слияния этой ветки читается как «у каждого игрока своё имя».

## Handoff клиента и LAN preview

- PR #14: https://github.com/gregkorneev/kidburg/pull/14, влит в `main` (`2324105`). Preview: `client/firefighter-preview.html`; сетевой адаптер: `client/stations/firefighter/network.js`; сборка раздаётся сервером из `dist/`.
- Запуск: `npm ci`, `npm run world:fixtures`, `npm run build`, `npm start`; открыть напечатанный LAN-адрес с `/firefighter-preview.html`. У каждого игрока должен быть отдельный аккаунт.
- Preview отправляет позиции и показывает удалённых игроков; игровые действия и прогресс станции остаются локальными до интеграции SG-06.
- Ветка `codex/lan-fire-demo` удалена после merge. Сохранять активные ветки `r2/server-integration`, `station/gameplay`, `gameplay/world-logic`, `r1/central-city`.
