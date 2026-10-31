# Current Work

**Station Gameplay, 2026-10-31:** `db734cf` добавляет общий детализированный облик персонажа и повседневный комплект с переключением на пожарную форму. Verify 80/80; обычный образ виден в браузере спереди и сзади, но сравнение с экипировкой и боковой ракурс не подтверждены из-за потери вкладки.

Обновлено: 2026-10-31.

## Текущая база

- `main` и `origin/main` на `f2a3fc4` (`server/client: код комнаты подставляется на компьютере сервера`). Изменения интеграционной ветки влиты fast-forward и отправлены в `origin/main`.
- Включены: вход по имени и коду комнаты; автоподстановка кода в UI на самом компьютере сервера; сохранение прогресса пожарного задания в SQLite; backend-мост `npc_talk` к локальной Ollama; основной клиент и пожарный network preview.
- Проверки после merge: `npm run verify` — 192/192, `/health` ok; `npm run build` успешно; `git diff --check` чистый. Vite всё ещё предупреждает о большом JS-чанке.
- Установка `OLLAMA_MODEL` нужна для ответов NPC. Сервер локально сообщает код комнаты; удалённым игрокам владелец сообщает его отдельно.

## Роли и Issues

| Область | Статус |
|---|---|
| Роль 2, S1/S2 | Влиты через PR #11; Issues #1–#5 закрыты. |
| Клиентский MVP | Влит через PR #14; Issue #12 закрыт. |
| Вход и интеграция | Вход по коду, SQLite-прогресс и backend `npc_talk` в `main` с `f2a3fc4`. |
| NPC UI | Ветка `codex/agent-ui-integration` (`fcd4885`) добавляет клиентский чат, Маруся доступна в данных мира; отдельная интеграционная ветка, ещё не в `main`. Проверена Claude: 196 тестов, build, браузер на одном компьютере. |
| Роль 2, S3 | Issue #6 открыт: `npc_talk` и `task_answer` есть в `main`; broadcast `chat` ещё не реализован. Issue #7 (боты и smoke/load) открыт. Координационный #8 открыт. Ветка роли: `r2/server-integration`. |
| Gameplay & World Logic | Issue #9 открыт; утверждён город с мэрией и пятью станциями. |
| Station Gameplay | Issue #10 открыт. SQLite-сценарий пожарного задания есть в `main`; новые визуальные коммиты `station/gameplay` (`c59f1da`, `0f6573b`, `1b99451`) не включены, потому что их локальное состояние окон нужно адаптировать к серверному `task_state`/SQLite. |
| Центральный город | Issue #13 открыт; отдельная ветка `r1/central-city`. |

## Проверить отдельно

- Физическое подключение второго компьютера в LAN.
- Полный разговор с NPC доступен после интеграции UI из `codex/agent-ui-integration`.
- Визуальное прохождение новых окон/рукава станции после их интеграции.
- Offline-сценарий и smoke/load.

## GitHub Issues

- Роль 2: [#6](https://github.com/gregkorneev/kidburg/issues/6), [#7](https://github.com/gregkorneev/kidburg/issues/7), [#8](https://github.com/gregkorneev/kidburg/issues/8), ветка `r2/server-integration`.
- Gameplay & World Logic: [#9](https://github.com/gregkorneev/kidburg/issues/9), ветка `gameplay/world-logic`.
- Station Gameplay: [#10](https://github.com/gregkorneev/kidburg/issues/10), ветка `station/gameplay`.
- Центральный город: [#13](https://github.com/gregkorneev/kidburg/issues/13), ветка `r1/central-city`.
- Клиент: [#12](https://github.com/gregkorneev/kidburg/issues/12), закрыт.
