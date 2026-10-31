# Database

Схема: `server/db/schema.sql` (источник истины). SQLite, WAL, файл `data/city.db` (не в git). Состояние: **схема есть, модуль доступа `server/db/index.js` не написан (S1)**.

Прогресс пожарного задания (`task_progress`, `task_id = firefighter_station_v1`): `state` — `{stage, equipped, windows: [h0,h1,h2,h3], carryingMannequin, mannequinDelivered}`, где `windows[i]` — число попаданий по окну `i` (0..12, 12 — потушено); `done` = `stage === 'completed'`. Записи прежнего формата (`fireHits` вместо `windows`) читаются с пересчётом в памяти, база меняется только при следующем действии игрока (ветка `codex/station-location-integration`). Схема таблицы не менялась.

Таблицы: `users` (scrypt-хеш, соль, внешность), `sessions` (SHA-256 токена, срок), `player_state` (позиция), `agent_memory` (пара пользователь–агент: карточки, сводка, реплики, темы), `task_progress`. Доступ только через функции модуля, не через сырое соединение.
