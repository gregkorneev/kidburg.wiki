# Networking

Контракт: `shared/protocol.js` (источник истины), `docs/PROJECT_CONTEXT.md` 4.3–4.4. Состояние: **контракт и валидация есть, сервера WebSocket нет (S1)**.

- Кодирование: MessagePack, бинарные кадры, поле `t`, `proto: 1`.
- Подключение: `POST /api/ws-ticket` (Bearer) → одноразовый тикет на 30 с → `GET /ws?ticket=…`; неверный тикет — 401 до апгрейда. Токен в `sessionStorage`.
- Типы сообщений и лимиты (`pos` 30/с, `chat` 5/с, `npc_talk` 1/с): в `shared/protocol.js`.
- Проверка скорости: `MAX_SPEED · 1.5 · dt`, иначе `correct`.
- Тесты: `tests/protocol.test.js` (encode/decode, validate) — проходят.
