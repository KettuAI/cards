```ui steps
title: Migration is halfway through
| Step | State | Detail | Time |
|---|---|---|---|
| Backup primary DB | done | Snapshot verified | 2m |
| Apply schema changes | done | 4 migrations applied | 1m |
| Backfill historical rows | running | 62% complete | 8m |
| Switch read traffic | waiting | Waiting on backfill | |
```
