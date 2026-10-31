# Networking

Контракт: `shared/protocol.js` (источник истины), `docs/PROJECT_CONTEXT.md` 4.3–4.4. Состояние: **контракт и валидация есть, сервера WebSocket нет (S1)**.

- Кодирование: MessagePack, бинарные кадры, поле `t`, `proto: 1`.
- Подключение: `POST /api/ws-ticket` (Bearer) → одноразовый тикет на 30 с → `GET /ws?ticket=…`; неверный тикет — 401 до апгрейда. Токен в `sessionStorage`.
- Типы сообщений и лимиты (`pos` 30/с, `chat` 5/с, `npc_talk` 1/с): в `shared/protocol.js`.
- Проверка скорости: `MAX_SPEED · 1.5 · dt`, иначе `correct`.
- Тесты: `tests/protocol.test.js` (encode/decode, validate) — проходят.
- `npc_talk` (ветка `r2/server-integration`): сервер проверяет частоту, длину (≤300), `agentId` из `world.npcs` и расстояние ≤ `TALK_DISTANCE` по серверной позиции, затем стримит `agent_queue`/`agent_token`/`agent_done` только отправителю; любой сбой — `agent_error` с тем же `reqId` (+ `error{too_far|rate_limit}` где это определено в lead-spec). Отключение клиента отменяет запрос к Ollama.
- Клиент (`client/ui/npc-chat-core.js`): отправляет `npc_talk {agentId, text, reqId: "c<N>"}`, принимает `agent_*` только с тем же `reqId`/`agentId`, одна реплика за раз; обрыв связи, `error` (`too_far`, `rate_limit`, `bad_msg`), `agent_error` или тишина 90 с завершают запрос ошибкой, после чего можно писать снова. Ответ не имитируется локально.
