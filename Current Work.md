# Current Work

Обновлено: 2026-10-31.

| Роль | Участник | Занято | Статус |
|---|---|---|---|
| 2. Сервер и интеграция | Codex — оркестратор; Claude Code подключается к сложным задачам | общая Wiki и проверка S0 | S0 завершён; следующий этап роли 2 — S1 |
| 1, 3, 4 | неизвестно | точки подключения — заглушки (`client/main.js`, `client/ui/index.js`, `server/agents/index.js`, `server/tasks/index.js`) | активности этих ролей в локальном коде пока не видно |

## Состояние репозитория

- Локальная ветка `main` на коммите `30c55d3` (`docs: enable autonomous commits and pushes`), синхронизирована с `origin/main`. Коммиты `184369b` и `2e7bc42` добавили команды Wiki и правила публикации.
- Тег `cp0-skeleton` указывает на завершённый S0-каркас (`450941a`).
- GitHub-репозиторий содержит опубликованную ветку `main`; основной код и инструкции синхронизированы.
- Ветки Wiki содержат локальные коммиты `d071b42`, `92c68cb`, `572b529`; удалённая Wiki пока недоступна и локальные записи не опубликованы.

## Проверки 2026-10-31

- `npm run verify`: успешно, 10 тестов; сервер запустился на случайном порту, `/health` ответил ожидаемым JSON.
- `npm run check:offline`: не запускается — отсутствует `scripts/check-offline.mjs` (это пункт плана S4).
- `git diff --check`: ошибок форматирования нет.

## План GitHub Issues для роли 2

- Рабочая ветка: `r2/server-integration`, создана от `main`.
- Координационный issue: [#8 — план S1–S3](https://github.com/gregkorneev/kidburg/issues/8).
- S1: [#1 SQLite DAL](https://github.com/gregkorneev/kidburg/issues/1), [#2 авторизация и тикеты](https://github.com/gregkorneev/kidburg/issues/2), [#3 WebSocket и игроки](https://github.com/gregkorneev/kidburg/issues/3).
- S2: [#4 фикстуры и зеркало кеша](https://github.com/gregkorneev/kidburg/issues/4), [#5 сохранение позиции](https://github.com/gregkorneev/kidburg/issues/5).
- S3: [#6 мосты агентов, задач и чата](https://github.com/gregkorneev/kidburg/issues/6), [#7 боты и сетевые smoke/load-проверки](https://github.com/gregkorneev/kidburg/issues/7).
- Все 8 issues открыты; проверка выполнена через GitHub Issues API. Код в ветке ещё не начинался.

## Предложенная роль Gameplay & World Logic

- Координационный Issue: [#9 — игровая логика и структура города](https://github.com/gregkorneev/kidburg/issues/9), содержит все GL-01…GL-09 в одном Issue.
- Отдельная ветка: `gameplay/world-logic`, создана от `main`; локальный worktree: `/Users/korneev/Desktop/city-gameplay`.
- Роль из `CITY_GAMEPLAY_SYSTEMS_ROLE.md` пока имеет статус предложения. Issue ограничен проектированием и спецификациями; каталоги, исполнители и изменения кода/контрактов нужно согласовать.

## Блокеры

- Чтобы создать GitHub Wiki-репозиторий, владелец должен сохранить первую страницу через веб-интерфейс GitHub. После этого нужно выполнить `npm run wiki:pull`, сверить объединение и опубликовать локальные записи через `npm run wiki:push`.
- `client/index.html` не создан: `npm run build` и `npm run dev` ещё не проверены и, согласно текущей структуре, не готовы.

S1–S4 — планы спецификации; их реализацию не следует считать готовой.
