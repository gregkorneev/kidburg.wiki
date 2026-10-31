# NPC and AI

Источник: `docs/PROJECT_CONTEXT.md` раздел 9, контракт `shared/agent-api.md`. Состояние: **в ветке `r2/server-integration` (не в `main`) работает разговорный мост: `reply()` стримит ответ локальной Ollama (`/api/chat`, только loopback), личность из `server/agents/personas/*.json`, память последних реплик в `agent_memory.turns`, очередь генераций**. Поиск карточек знаний, эмбеддинги, шаблонный запасной ответ — по-прежнему план роли 3.

Настройка: `OLLAMA_MODEL=<имя из ollama list>` (обязательна; модель в коде не вшита), `OLLAMA_URL` (только `127.0.0.1`/`localhost`), `AGENT_MAX_CONCURRENT`, `AGENT_MAX_QUEUE`, `AGENT_NUM_PREDICT`, `OLLAMA_NUM_CTX`, таймауты `OLLAMA_IDLE_TIMEOUT_MS`/`OLLAMA_TOTAL_TIMEOUT_MS`, `NPC_TALK_MAX_CHARS`, `NPC_TALK_PER_SEC`. Без модели сервер стартует и предупреждает в журнале, а игрок получает `agent_error`. Проверено вживую на машине сервера с `Qwen3:latest`; в браузере диалог не проверялся.

План: тема реплики → память пары игрок–агент → гибридный поиск карточек (BM25 со стеммингом, позже `bge-m3`) со штрафом за уже сказанное → короткий промпт (≤800 токенов) → Ollama `qwen3:8b` со стримингом → обновление памяти; при таймауте ≈20 с — шаблонный ответ. Два слота генерации, очередь с `onQueue`.

Открыто: библиотеку русского стемминга выбирает роль 3 (см. `docs/CONTRACT_CHANGES.md`). Скорость `qwen3:8b` не измерена.
