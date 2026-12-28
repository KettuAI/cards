```ui timeline
title: Checkout recovered in 26 minutes
| Time | What | Detail | State |
|---|---|---|---|
| 14:02 | Deploy v2.14 | Rolled out to EU region | |
| 14:08 | Payment timeouts spike | 502 rate reached 18% | error |
| 14:19 | Traffic shifted to backup | EU primary drained | warn |
| 14:34 | Checkout recovered | Error rate back to 0.1% | recovered |
```
