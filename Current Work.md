# Current Work

**Station Gameplay, 2026-10-31:** `db734cf` добавляет общий детализированный облик персонажа и повседневный комплект с переключением на пожарную форму. Verify 80/80; обычный образ виден в браузере спереди и сзади, но сравнение с экипировкой и боковой ракурс не подтверждены из-за потери вкладки.

Обновлено: 2026-10-31.

## Текущая база

- `main` и `origin/main` на `c51881d` (`Merge branch 'codex/agent-ui-integration'`). Клиентский NPC UI слит и отправлен.
- Включены: вход по имени и коду комнаты с автоподстановкой на серверном компьютере; SQLite-прогресс пожарного задания; backend `npc_talk` к Ollama; клиентская панель потокового диалога; основной клиент и сетевой preview пожарной локации.
- Проверки: `npm run verify` — 209/209, `/health` ok; `npm run build` успешно; `git diff --check` чистый. Vite предупреждает о крупном JS-чанке.
- Ручная проверка: вход через `127.0.0.1`, открытие разговора с Терапевтом и получение ответа `Qwen3:latest` успешны на одном компьютере. Второй физический компьютер не проверен.
- Для ответов NPC задайте `OLLAMA_MODEL`; серверный компьютер сообщает код комнаты, удалённым игрокам его передают вручную.

## Роли и Issues

| Область | Статус |
|---|---|
| Роль 2, S1/S2 | Влиты через PR #11; Issues #1–#5 закрыты. |
| Клиентский MVP | Влит через PR #14; Issue #12 закрыт. |
| Вход и интеграция | Вход по коду, SQLite-прогресс и backend `npc_talk` в `main` с `f2a3fc4`. |
| NPC UI | Слит в `main` коммитом `c51881d`: панель диалога, `npc_talk`, потоковый ответ; Терапевт проверен в браузере с Ollama. |
| Роль 2, S3 | Issue #6 открыт: `npc_talk` и `task_answer` есть в `main`; broadcast `chat` ещё не реализован. Issue #7 (боты и smoke/load) открыт. Координационный #8 открыт. Ветка роли: `r2/server-integration`. |
| Gameplay & World Logic | Issue #9 открыт; утверждён город с мэрией и пятью станциями. |
| Station Gameplay | Issue #10 открыт. SQLite-сценарий пожарного задания есть в `main`; новые визуальные коммиты `station/gameplay` (`c59f1da`, `0f6573b`, `1b99451`) не включены, потому что их локальное состояние окон нужно адаптировать к серверному `task_state`/SQLite. |
| Центральный город | Issue #13 открыт; отдельная ветка `r1/central-city`. |

## Проверить отдельно

- Физическое подключение второго компьютера в LAN.
- Полный диалог NPC проверен на одном компьютере; отдельно проверить его с удалённого LAN-клиента.
- Визуальное прохождение новых окон/рукава станции после их интеграции.
- Offline-сценарий и smoke/load.

## GitHub Issues

- Роль 2: [#6](https://github.com/gregkorneev/kidburg/issues/6), [#7](https://github.com/gregkorneev/kidburg/issues/7), [#8](https://github.com/gregkorneev/kidburg/issues/8), ветка `r2/server-integration`.
- Gameplay & World Logic: [#9](https://github.com/gregkorneev/kidburg/issues/9), ветка `gameplay/world-logic`.
- Station Gameplay: [#10](https://github.com/gregkorneev/kidburg/issues/10), ветка `station/gameplay`.
- Центральный город: [#13](https://github.com/gregkorneev/kidburg/issues/13), ветка `r1/central-city`.
- Клиент: [#12](https://github.com/gregkorneev/kidburg/issues/12), закрыт.
