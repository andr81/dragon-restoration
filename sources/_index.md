---
title: "Источники — реставрация Дракона"
type: project-doc
kind: overview
created: 2026-06-28
updated: 2026-06-28
status: active
tags: [sources, dragon]
summary: "Все источники проекта. Фильтруются по kind / topic / status / rating."
---

# Источники

> Один источник = одна заметка `sources/<slug>.md` с `type: source`.
> В теле заметки — выписки/цитаты/выводы на русском. Оригинал — по `url:`.

## Все источники

```dataview
TABLE WITHOUT ID
  file.link AS "Заметка",
  kind AS "Тип",
  language AS "Язык",
  rating AS "⭐",
  status AS "Статус",
  topic AS "Темы"
FROM "sources"
WHERE type = "source"
SORT rating DESC, file.name ASC
```

## К прочтению (todo / reading)

```dataview
TABLE WITHOUT ID file.link AS "Заметка", kind AS "Тип", topic AS "Темы"
FROM "sources"
WHERE type = "source" AND (status = "todo" OR status = "reading")
SORT file.ctime DESC
```

## По темам — restoration

```dataview
LIST
FROM "sources"
WHERE type = "source" AND contains(topic, "restoration")
SORT rating DESC
```

## По темам — methodology

```dataview
LIST
FROM "sources"
WHERE type = "source" AND contains(topic, "methodology")
SORT rating DESC
```

## По темам — hangar

```dataview
LIST
FROM "sources"
WHERE type = "source" AND contains(topic, "hangar")
SORT rating DESC
```

## По темам — tools / materials

```dataview
TABLE WITHOUT ID file.link AS "Заметка", topic AS "Темы", rating AS "⭐"
FROM "sources"
WHERE type = "source" AND (contains(topic, "tools") OR contains(topic, "materials"))
SORT rating DESC
```

## По темам — dragon-class

```dataview
LIST
FROM "sources"
WHERE type = "source" AND contains(topic, "dragon-class")
SORT rating DESC
```

## Топ-источники (rating ≥ 4)

```dataview
TABLE WITHOUT ID file.link AS "Заметка", kind, topic, summary
FROM "sources"
WHERE type = "source" AND rating >= 4
SORT rating DESC
```
