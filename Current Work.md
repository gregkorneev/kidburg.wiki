# Current Work

Обновлено: 2026-10-31.

| Роль | Координация | Статус |
|---|---|---|
| 2. Сервер и интеграция | Codex координирует и проверяет; Claude Code выполняет сложные задачи | S1 и S2 влиты в `main` через [PR #11](https://github.com/gregkorneev/kidburg/pull/11), merge `50bd4eaf`. Issues #1–#5 закрыты. Остаются #6 и #7 в `r2/server-integration`. |
| 1. Клиент и 3D | Claude Code по промпту Codex; Codex проверил diff и проверки | MVP завершён в `r1/client-mvp` (`e38cbad`), [Issue #12 закрыт](https://github.com/gregkorneev/kidburg/issues/12). Ветка пока не влита в `main`; UI `client/ui` остаётся в зоне роли 4. |
| Gameplay & World Logic | Issue #9, комплект MD-спецификаций | Владелец утвердил состав города (мэрия + пять станций); Issue #9 обновлён. Первая полнофункциональная станция, карта/координаты и обновление `docs/PROJECT_CONTEXT.md` остаются открытыми. |
| Station Gameplay | Issue #10 назначен; разрешение тимлида на компоненты подтверждено автором запроса | SG-06: спецификация и изолированный SQLite task handler опубликованы в `station/gameplay` (`d25b513`). Серверные тесты и полный verify проходят. WebSocket dispatch, авторитетные мировые координаты объектов и проверка направления тушения требуют интеграции роли 2; локальный preview доступен на `/firefighter-preview.html`. |
| Роли 1 и 4 | Issues/границы по назначению | Требуется координация с серверным API до интеграции. |

## Состояние репозитория

- `main` содержит S0, S1 и S2. S1 включает SQLite DAL, REST-авторизацию, одноразовые WS-тикеты и синхронизацию игроков; S2 — фикстуры мира, зеркало кеша чанков и сохранение позиций.
- Проверка файлов мира до старта отклоняет отсутствующие или изменённые чанки, чтобы зеркало соответствовало реально доступному миру.
- PR #11 слит merge-коммитом `50bd4eafaab141e7bef4095eb0b427ba9c76c7f3`; целевая роль2-ветка `r2/server-integration` сохраняется для оставшихся S3 задач.
- Issues #1–#5 закрыты. Координационный #8 оставлен открытым; в нём отмечены выполненные задачи, а #6/#7 остаются незавершёнными.

## Проверки

- `npm run verify` на `main`: 61/61 тест, `/health` ok.
- `git diff --check` прошёл при ревью.
- Реальные LAN-клиенты, отдельный офлайн-ноутбук и smoke/load для S3 ещё не проверялись.

## Открытые вопросы

- `docs/lead-spec.md` и Issues по-разному группируют smoke-клиент относительно этапов. Фикстуры выполнены в #4; smoke/load остаётся в Issue #7.
- `npm run build` и `npm run verify` проходят на ветке клиентского MVP; интеграция ветки в `main` ещё не выполнена.
- Следующие задачи роли 2: [#6 — WebSocket-мосты](https://github.com/gregkorneev/kidburg/issues/6) и [#7 — боты и smoke/load](https://github.com/gregkorneev/kidburg/issues/7).
- Клиентская задача [#12 — 3D-клиент и сетевой цикл](https://github.com/gregkorneev/kidburg/issues/12) выполнена в `r1/client-mvp` и ждёт интеграции в `main`.

## GitHub Issues

- Роль 2: [#8 — план S1–S3](https://github.com/gregkorneev/kidburg/issues/8); завершены [#1](https://github.com/gregkorneev/kidburg/issues/1)–[#5](https://github.com/gregkorneev/kidburg/issues/5), открыты [#6](https://github.com/gregkorneev/kidburg/issues/6) и [#7](https://github.com/gregkorneev/kidburg/issues/7). Общая ветка роли — `r2/server-integration`.
- Клиент роли 1: [#12 — браузерный 3D-клиент](https://github.com/gregkorneev/kidburg/issues/12), отдельная ветка `r1/client-mvp`.
- Gameplay & World Logic: [#9](https://github.com/gregkorneev/kidburg/issues/9), ветка `gameplay/world-logic`.
- Station Gameplay: [#10](https://github.com/gregkorneev/kidburg/issues/10), ветка `station/gameplay`.
