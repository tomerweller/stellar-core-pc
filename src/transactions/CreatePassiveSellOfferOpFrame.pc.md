## Pseudocode: stellar-core/src/transactions/CreatePassiveSellOfferOpFrame.cpp

"change from CreatePassiveOfferOp to ManageOfferOp"

### ManageSellOfferOpHolder (constructor)

```
manageOffer = new MANAGE_SELL_OFFER
manageOffer.amount = createPassiveOp.amount
manageOffer.buying = createPassiveOp.buying
manageOffer.selling = createPassiveOp.selling
manageOffer.offerID = 0
manageOffer.price = createPassiveOp.price
manageOffer.sourceAccount = op.sourceAccount
```

NOTE: CreatePassiveSellOfferOpFrame inherits from
ManageSellOfferOpFrame with isPassive=true. All
logic is in [ManageSellOfferOpFrame](ManageSellOfferOpFrame.pc.md).

## Summary
| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~15 | ~10 |
| Functions | 1 | 1 |
