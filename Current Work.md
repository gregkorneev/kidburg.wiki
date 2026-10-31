# Current Work

**Художественный аудит пожарной станции, 2026-10-31:** запрос на отдельный прототип cartoon 3D до утверждения стиля. Полученное вложение содержит только текст, изображение-референс не получено. В `station/gameplay` нет локальных GLB/glTF и установленного Blender; кандидат CC0 с ригом найден, но не проверен на соответствие референсу и пригодность одежды. Прототип и замеры FPS/draw calls/памяти не выполнены. См. Development Log.

**Station Gameplay, 2026-10-31:** `db734cf` добавляет общий детализированный облик персонажа и повседневный комплект с переключением на пожарную форму. Verify 80/80; обычный образ виден в браузере спереди и сзади, но сравнение с экипировкой и боковой ракурс не подтверждены из-за потери вкладки.

Обновлено: 2026-10-31.

**Интеграция станции, 2026-10-31:** ветка `codex/station-location-integration` (`7c77427`) переносит тушение четырёх окон, рукав, экипировку и катушку на серверное состояние. Verify 219/219, build и `git diff --check` чисто; в браузере на одной машине подтверждены окно → SQLite, восстановление после перезагрузки, переход к `rescue` после последнего окна. Подробности: [[Development Log]].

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
| Station Gameplay | Issue #10 открыт. SQLite-сценарий пожарного задания есть в `main`. Окна, рукав, экипировка и катушка (`c59f1da`, `0f6573b`, `1b99451`) интегрированы с серверным состоянием в ветке `codex/station-location-integration` (`7c77427`, от `f2a3fc4`): `windows[4]` в `task_state` и SQLite, миграция старых записей. В `main` не слита; слияние с `main` (`c51881d`) конфликтует в `client/stations/firefighter/preview.js`; `db734cf` (образ персонажа) не включён. |
| Центральный город | Issue #13 открыт; отдельная ветка `r1/central-city`. |

## Проверить отдельно

- Физическое подключение второго компьютера в LAN.
- Полный диалог NPC проверен на одном компьютере; отдельно проверить его с удалённого LAN-клиента.
- Прохождение станции в ветке `codex/station-location-integration` вручную с реальной мышью (захват курсора) и всех четырёх окон: в браузере проверены нижнее левое окно, восстановление состояния и переход к `rescue`; подъём манекена, сдача и итог не проходились.
- Слияние `codex/station-location-integration` с `main`: конфликт в `preview.js`; судьба `db734cf` из `station/gameplay`.
- Offline-сценарий и smoke/load.

## GitHub Issues

- Роль 2: [#6](https://github.com/gregkorneev/kidburg/issues/6), [#7](https://github.com/gregkorneev/kidburg/issues/7), [#8](https://github.com/gregkorneev/kidburg/issues/8), ветка `r2/server-integration`.
- Gameplay & World Logic: [#9](https://github.com/gregkorneev/kidburg/issues/9), ветка `gameplay/world-logic`.
- Station Gameplay: [#10](https://github.com/gregkorneev/kidburg/issues/10), ветка `station/gameplay`.
- Центральный город: [#13](https://github.com/gregkorneev/kidburg/issues/13), ветка `r1/central-city`.
- Клиент: [#12](https://github.com/gregkorneev/kidburg/issues/12), закрыт.
