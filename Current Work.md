# Current Work

**Station Gameplay, 2026-10-31:** `1b99451` добавляет вращающийся барабан с витками и выходом рукава по касательной. Угол и число витков зависят от изменения расстояния до ствола и радиуса барабана. Verify 79/79, `/health` ok; визуальный проход разматывания в браузере не подтверждён.

**Station Gameplay, 2026-10-31:** `0f6573b` добавляет локальному превью рукав из динамических сегментов между катушкой и стволом, ограничение дальности, форму и зону безопасности. Verify 78/78, `/health` ok, Vite HTTP 200. Визуальный проход и поведение рукава при движении не подтверждены: доступ к управлению браузером ранее прервался. `npm run build` в этой ветке по-прежнему не проходит из-за отсутствующего `client/index.html`.

**Station Gameplay, 2026-10-31:** в `station/gameplay` опубликован `c59f1da`: локальное превью с четырьмя окнами, отдельным прогрессом, рукавом и струёй. Серверный автомат не изменён. `npm run verify` — 76/76, `/health` ok; Vite preview HTTP 200 и начальная сцена открыта. Полный проход в браузере не подтверждён: соединение с тестовой вкладкой прервалось. `npm run build` в этой ветке не проходит: отсутствует `client/index.html`, который ожидает текущая конфигурация. Интеграция с клиентом из main и проверка полного игрового прохода остаются задачами.

**Код комнаты на экране владельца, 2026-10-31:** `codex/integrate-room-login-firefighter` на `f2a3fc4` (не слита): `GET /api/local-room` отдаёт код только соединениям с самого компьютера сервера, экран входа подставляет его в поле. Verify 192/192, build успешен. Ветка `codex/agent-ui-integration` этого изменения пока не содержит.

Обновлено: 2026-10-31.

| Роль | Координация | Статус |
|---|---|---|
| 2. Сервер и интеграция | Codex координирует; Claude Code выполняет сложные задачи | S1/S2 влиты через [PR #11](https://github.com/gregkorneev/kidburg/pull/11). #1–#5 закрыты; #6/#7 открыты в `r2/server-integration`. |
| 1. Клиент и 3D | Реализация проверена и влита | MVP, вход/выход и сетевой preview пожарной локации влиты через [PR #14](https://github.com/gregkorneev/kidburg/pull/14), merge `2324105`. Issue #12 закрыт. Обе страницы собираются вместе; токен хранится в `sessionStorage`. |
| Мост NPC → Ollama (часть #6) | Ветка `r2/server-integration`, коммиты `8b10684`, `2cfda7c` | `npc_talk` стримит ответ локальной Ollama; verify 134/134, живой диалог с `Qwen3:latest`. Ждёт ревью Codex и роли 3 (правки в `server/agents/`); `chat` и `task_answer` из #6 не сделаны; в `main` не слито. Запуск: `OLLAMA_MODEL=<имя> npm start`. |
| LAN-вход по коду комнаты | Ветка `codex/lan-room-login`, коммит `07678d9` | Вход по имени и коду из четырёх букв вместо пароля реализован и проверен (118/118); ждёт ревью Codex, в `main` не слит. |
| Прогресс пожарной станции в SQLite | Ветка `codex/firefighter-db-progress`, коммиты `68fcce5`, `674229d` (от `main` `2324105`) | `task_answer`/`task_state` подключены: сервер хранит и проверяет прогресс (владелец, позиция, взгляд, порядок, частота), клиент показывает состояние с сервера; verify 137/137; две учётные записи проверены на одной машине. Ждёт ревью Codex; в `main` не слита, Issue #10 открыт. |
| Интеграция трёх веток | Ветка `codex/integrate-room-login-firefighter`, коммиты `8299960`, `59cdeaf` | Вход по коду, прогресс пожарной станции и мост `npc_talk` собраны вместе, конфликты разрешены; verify 179/179, build успешен. Ждёт ревью Codex; в `main` не слита. |
| Интеграция + UI разговора с NPC | Ветка `codex/agent-ui-integration` (от `origin/main`, поверх `59cdeaf`), коммиты `9e4ae06`, `20eb78b`, `59b4b11`, `fcd4885` | Игрок входит по коду, подходит к NPC (подсказка `E`), пишет реплику и получает потоковый ответ локальной Ollama; Маруся Громова доступна и в основном клиенте, и в `/firefighter-preview.html`; прогресс станции восстанавливается с сервера. Verify 196/196, build успешен; в браузере проверено на одном компьютере с `Qwen3:latest`. Ждёт ревью Codex; в `main` не слита, Issues #6 и #10 открыты. |
| Gameplay & World Logic | Issue #9, комплект GL-документов | Утверждён город (мэрия + пять станций); реализация города, первой станции и сквозные критерии остаются открытыми. |
| Station Gameplay | Issue #10 назначен; разрешение тимлида на компоненты подтверждено автором запроса | SG-06: handler зарегистрирован через `server/tasks/index.js`, SQLite-restore и проверки `fire_hit` опубликованы в `station/gameplay` (`9075587`). Verify 75/75. WebSocket dispatch, heading и мировые точки ждут роли 2; preview в `main` доступен по `/firefighter-preview.html`. |
| Central City | Issue #13, ветка `r1/central-city` | Реализация центральной площади/города не интегрирована; Issue #13 открыт. |

## Состояние репозитория

- `main` на `2324105` содержит серверные S1/S2, клиентский MVP, авторизацию и страницу сетевого preview пожарной локации.
- Проверка файлов мира до старта отклоняет отсутствующие или изменённые чанки, чтобы зеркало соответствовало реально доступному миру.
- PR #11 слит через merge `50bd4eaf`; PR #14 — через merge `2324105e`. Ветка `r2/server-integration` остаётся для #6/#7.
- #1–#5 и #12 закрыты. #6, #7, #8, #9, #10 и #13 остаются открытыми.

## Проверки

- `npm run build` на `main`: успешно; есть предупреждение Vite о чанке около 599 KB.
- `npm run verify` на `main`: 105/105 тестов, `/health` ok.
- `git diff --check` прошёл при ревью.
- localhost и LAN-IP проверены на одном компьютере. Подключение второго физического устройства и отдельный офлайн-компьютер ещё не проверялись.

## Открытые вопросы

- `docs/lead-spec.md` и Issues по-разному группируют smoke-клиент относительно этапов. Фикстуры выполнены в #4; smoke/load остаётся в Issue #7.
- Preview готов для первого показа; подключение второго физического устройства нужно проверить отдельно.
- Следующие задачи роли 2: [#6 — WebSocket-мосты](https://github.com/gregkorneev/kidburg/issues/6) и [#7 — боты и smoke/load](https://github.com/gregkorneev/kidburg/issues/7).
- Клиентская задача [#12 — 3D-клиент и сетевой цикл](https://github.com/gregkorneev/kidburg/issues/12) закрыта после merge PR #14.

## GitHub Issues

- Роль 2: [#8 — план S1–S3](https://github.com/gregkorneev/kidburg/issues/8); завершены [#1](https://github.com/gregkorneev/kidburg/issues/1)–[#5](https://github.com/gregkorneev/kidburg/issues/5), открыты [#6](https://github.com/gregkorneev/kidburg/issues/6) и [#7](https://github.com/gregkorneev/kidburg/issues/7). Общая ветка роли — `r2/server-integration`.
- Клиент роли 1: [#12 — браузерный 3D-клиент](https://github.com/gregkorneev/kidburg/issues/12), закрыт; работа интегрирована в `main` через PR #14.
- Gameplay & World Logic: [#9](https://github.com/gregkorneev/kidburg/issues/9), ветка `gameplay/world-logic`.
- Station Gameplay: [#10](https://github.com/gregkorneev/kidburg/issues/10), ветка `station/gameplay`.
- Центральный город: [#13](https://github.com/gregkorneev/kidburg/issues/13), ветка `r1/central-city`.
