```ui files
title: PR #482 updates checkout retry logic
| Path | Lines +added -removed | Note |
|---|---|---|
| src/payments/retry.ts | +64 -18 | Exponential backoff with jitter |
| src/payments/retry.test.ts | +82 -0 | Added timeout and cap tests |
| src/payments/legacy-queue.ts | +0 -45 | Removed unused fallback queue |
```
