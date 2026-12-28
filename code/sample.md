```ui code
title: Exponential backoff with capped jitter
file: src/payments/retry.ts
lang: ts
| Line | Code | Note |
|---|---|---|
| 1 | export function backoffMs(attempt: number): number { | |
| 2 |   const base = Math.min(30_000, 250 * 2 ** attempt) | Caps exponential growth at 30 seconds |
| 3 |   return Math.round(base * (0.5 + Math.random() * 0.5)) | Adds jitter so retries do not stampede |
| 4 | } | |
```
