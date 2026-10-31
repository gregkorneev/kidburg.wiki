# Architecture Decisions

| № | Решение | Причина | Источник |
|---|---|---|---|
| 1 | Three.js + Vite, `WebGLRenderer`, без WebGPU | по `http://IP` WebGPU недоступен | PROJECT_CONTEXT §3 |
| 2 | Fastify + `ws` + MessagePack + SQLite (`better-sqlite3`) | простота, офлайн, один процесс | §3 |
| 3 | Ollama нативно, `qwen3:8b` + `bge-m3` | локальный ИИ на M4 Pro | §3 |
| 4 | Зеркало кеша ведёт сервер | гарантирует лимит 10% | §4.2 |
| 5 | Один корневой `package.json`, без workspaces | простота для четверых | lead-spec S0 |
| 6 | Trunk-based Git, worktree на агента | быстрый ритм хакатона | §5.3 |
| 7 | S0: `scripts/start.mjs` минимальный (запуск + адреса), полный в S4 | `npm start` нужен для приёмки S0 | решение Claude Code, S0 |
| 8 | Wiki — общая память; доступ через `scripts/wiki.mjs` | один механизм для Codex и Claude Code | стартовый промпт человека |
| 9 | Дополнительные константы в `shared/constants.js` (`SPEED_TOLERANCE`, `PROTO_VERSION`, `WORLD_SIZE_*`, `CLIENT_CONSTS`) и `LIMITS` в protocol.js | убрать «магические числа» | S0; значения спецификации не менялись |

## Расхождения в исходных документах (выявлены, не исправлены)
- `lead-spec` §5 описывает префаб `{id,name,model}`, `PROJECT_CONTEXT` §4.5 — с `collider`. В `shared/chunk-format.md` взят вариант с `collider`; формат коллайдера не определён.
- Путь WebSocket: `PROJECT_CONTEXT` называет `/ws`, `lead-spec` указывает только `?ticket=`. Принят `/ws`.
- `client/index.html` отнесён к роли 1, но нужен для `build`/`dev` роли 2; заглушки не предусмотрено.
- `PROJECT_CONTEXT` §5.1 относит `tests/` к роли 2, а тесты остальных ролей (автомат задач, агенты) лежат в их папках — правило размещения не оговорено.
- Стартовый промпт требует WebXR в итоговой игре, `PROJECT_CONTEXT` откладывает его после черновика: считаем отложенным, но обязательным.
