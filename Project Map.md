# Карта проекта

```mermaid
flowchart LR
  user["Игрок"] --> browser["Браузер<br/>Three.js + Preact"]
  browser --> city["Центральный город"]
  city --> stations["5 станций<br/>пожарная · пекарня · цветочная · радио · музыка"]
  browser <-->|"HTTP / WS ticket / WebSocket"| api["Node.js + Fastify"]
  browser -. "использует" .-> contract["shared/ протоколы"]
  api -. "использует те же контракты" .-> contract
  api --> game["Игровая сессия<br/>движение · чанки · предметы"]
  api --> task["Задания и сохранение"]
  api --> ai["Наставники"]
  task --> sqlite["SQLite"]
  ai --> sqlite
  ai -. "необязательно" .-> ollama["Локальная Ollama"]
  api --> files["Сгенерированный мир"]
  admin["Control Center"] --> api
```

## Узлы Wiki

- Вход и краткий статус: [[Home]], [[Current Work]].
- Физические помещения и сценарии: [[Professional Stations]].
- Сеть, мир, база и AI: [[Networking]], [[World Streaming]], [[Database]], [[NPC and AI]].
- Каталоги и контракты: [[Codebase Guide]], [[Architecture]].
- Проверки и незакрытые границы: [[Testing]], [[Known Issues]].

Для графа Obsidian откройте `Project Map.canvas` в папке Wiki. Карта в Markdown выше остаётся читаемой на GitHub Wiki и без Obsidian.
