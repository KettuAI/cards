```ui schema
title: Refunds and items both hang on the order
| Table | Column | Type | Links to |
|---|---|---|---|
| refunds | id | uuid | |
| refunds | order_id | uuid | orders.id |
| refunds | amount | int | |
| orders | id | uuid | |
| orders | total | int | |
| orders | paid_at | time | |
| order_items | id | uuid | |
| order_items | order_id | uuid | orders.id |
| order_items | price | int | |
```
