```ui tree
title: Refunds split into three files, the old one goes
| Path | Change | Note |
|---|---|---|
| src/refund/tax.ts | New | Only how tax goes back |
| src/refund/partial.ts | New | Part of an order |
| src/refund/index.ts | Changed | Nothing but the way in |
| src/legacy/refund.ts | Removed | |
| test/refund.test.ts | Changed | Six more cases |
```
