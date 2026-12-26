```ui trace
title: The order query takes most of the 940 ms
| Step | Start | Duration | Inside | Note |
|---|---|---|---|---|
| GET /orders | 0 | 940 | | |
| Check the session | 12 | 46 | GET /orders | |
| Load orders | 64 | 610 | GET /orders | |
| Query orders | 70 | 520 | Load orders | no index |
| Query customers | 594 | 74 | Load orders | |
| Shipping rates | 682 | 180 | GET /orders | timeout, tried again |
| Render | 868 | 66 | GET /orders | |
```
