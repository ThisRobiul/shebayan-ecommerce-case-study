# Synthetic workflow

1. Shopper selects a variant
2. Server rechecks coupon and stock
3. Commit order and reserve or decrement stock per channel
4. Fulfil, cancel or reconcile by state

Expected result: Repeated COD order returns one receipt.
