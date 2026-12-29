```ui checks
title: 1 failed and 1 warning across 48 checks
time: 14.2s
| Name | State | Detail |
|---|---|---|
| Typecheck | pass | 0 errors |
| Lint | pass | Clean |
| Refund flow | fail | Expected 200\nReceived 409 conflict |
| Retry backoff | warn | Took 4.8s (budget 3.0s) |
| Unit suite (44) | pass | 44 passed |
```
