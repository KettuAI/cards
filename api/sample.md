```ui api
title: Refunds take four calls
| Method | Path | What it does | Returns |
|---|---|---|---|
| POST | /orders/{id}/refunds | Starts a refund, of the whole order or a part | 201 |
| GET | /orders/{id}/refunds | Lists the refunds of an order | 200 |
| PATCH | /refunds/{id} | Changes the reason, until it is paid out | 200 |
| DELETE | /refunds/{id} | Takes back a refund that is not paid out yet | 204 |
```
