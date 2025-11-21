---
tags:
  - monthly
---
# Monthly Review for <% tp.date.now("YYYY-MM") %>

<%*
const monthStart = tp.date.now("YYYY-MM-01");
const nextMonthStart = tp.date.now("YYYY-MM-01", "P1M");
const monthEnd = tp.date.now("YYYY-MM-DD", -1, nextMonthStart);
-%>

```journal-nav

```

## Monthly Summary

```dataviewjs
const pages = dv.pages('"Daily Notes" AND #daily')
    .where(p => {
        const d = dv.date(p["journal-date"]);
        const monthStart = dv.date("<% monthStart %>");
        const nextMonthStart = dv.date("<% nextMonthStart %>");
        return d >= monthStart && d < nextMonthStart;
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
WHERE !completed AND date(journal-date) >= date("<% monthStart %>") AND date(journal-date) <= date("<% monthEnd %>")
GROUP BY file.link
```

## Completed Tasks
```dataview
TASK
FROM "Daily Notes" AND #daily
WHERE completed AND date(journal-date) >= date("<% monthStart %>") AND date(journal-date) <= date("<% monthEnd %>")
GROUP BY file.link
```