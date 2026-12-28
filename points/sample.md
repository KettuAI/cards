```ui points
title: Three bottlenecks account for 82% of load time
| Point | Why | Figure |
|---|---|---|
| Uncompressed hero image | Served as raw 4.2 MB PNG instead of WebP | 1.4 s |
| Blocking font stylesheet | Delays first paint on mobile connections | 620 ms |
| Duplicate analytics tags | Two SDK bundles initialize sequentially | 390 ms |
```
