# Dashboard

## Still to learn

```dataview
TABLE status, tags, dateformat(file.mtime, "yyyy-MM-dd") AS "Last practised"
FROM "chunks"
WHERE status != "mastered"
SORT file.mtime ASC
```

## Chunks per status

```dataview
TABLE length(rows) AS "Chunk files", join(rows.file.link, ", ") AS "Which"
FROM "chunks"
GROUP BY status
```
