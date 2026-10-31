# Architecture

Источник: `docs/PROJECT_CONTEXT.md` раздел 4. Реализовано на S0 только то, что отмечено «есть».

```
Браузеры (three.js, Preact) <-- HTTP + WebSocket (MessagePack) --> Сервер Node.js
                                                   ├─ HTTP и авторизация            (S1)
                                                   ├─ WebSocket-шлюз                (S1)
                                                   ├─ Мир и чанки, зеркало кеша     (S2)
                                                   ├─ Агенты ──> Ollama             (роль 3; заглушка есть)
                                                   ├─ Задачи (конечные автоматы)    (роль 4; заглушка есть)
                                                   └─ SQLite, файлы чанков          (схема есть)
```

**Стек:** Node.js ≥22 (проверено на v26.4.0), Fastify + `@fastify/static`, `ws`, `@msgpack/msgpack`, `better-sqlite3`, Three.js, Vite, Preact; Ollama (`qwen3:8b`, `bge-m3`) нативно.

**Границы.** Клиент ничего не решает про кеш: сервер ведёт зеркало кеша каждого клиента и командует `chunk_load`/`chunk_unload`. Модули ролей подключаются через `registerAgents(app, ctx)`, `registerTasks(app, ctx)`, `mountUI(api)`. Контракты: `shared/` (источник истины).

Ограничения: тик 15 Гц, хост сам играет, никаких внешних адресов.
