---
tags:
  - weekly
---
# Weekly Review for <% tp.date.now("YYYY-[W]WW") %>

<%*
const weekStart = tp.date.weekday("YYYY-MM-DD", 0);
const weekEnd = tp.date.weekday("YYYY-MM-DD", 6);
-%>

```journal-nav

```

## Weekly Summary

```dataviewjs
const pages = dv.pages('"Daily Notes" AND #daily')
    .where(p => {
        const d = dv.date(p["journal-date"]);
        const weekStart = dv.date("<% weekStart %>");
        const weekEnd = dv.date("<% weekEnd %>");
        return d >= weekStart && d <= weekEnd;
    })
    .sort(p => p["journal-date"]);

const dailySummary = pages
    .map(p => {
        const tasks = p.file.tasks;
        const total = tasks.length;
        const completed = tasks.where(t => t.completed).length;
        return [p.file.link, completed, total];
    });

dv.table(["Day", "Completed", "Total"], dailySummary);
```

## Pending Tasks
```dataview
TASK
FROM "Daily Notes" AND #daily
WHERE !completed AND date(journal-date) >= date("<% weekStart %>") AND date(journal-date) <= date("<% weekEnd %>")
GROUP BY file.link
```

## Completed Tasks
```dataview
TASK
FROM "Daily Notes" AND #daily
WHERE completed AND date(journal-date) >= date("<% weekStart %>") AND date(journal-date) <= date("<% weekEnd %>")
GROUP BY file.link
```
