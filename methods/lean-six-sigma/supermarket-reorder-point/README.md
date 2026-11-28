# Supermarket with a reorder point

## What this model shows

A lean **supermarket**: a small store of finished items that customers pull
from. When stock runs low, a replenishment order goes to a supplier, and the
items arrive after a lead time. This is the classic reorder-point policy:
when the stock position falls to the **reorder point** (5), order a fixed
**quantity** (10).

The model answers the supermarket question: how often does a customer find
an item waiting, and how much stock does that take?

## How the model works

1. *Initial Stock* puts 10 items on the shelf at the start.
2. *Customers* send in a customer order about every 5 minutes.
3. *Order Desk* takes no time. It keeps the books for each order (see
   below) and, when stock is low, sends a *Replenishment Order* to the
   *Supplier*.
4. *Supplier* takes 30 to 60 minutes (the lead time), then splits the
   replenishment order into 10 items.
5. *Receiving* numbers each item and sends it to the *Supermarket*.
6. *Supermarket* pairs each customer order with one item and sends the pair
   to *Delivery*.

## How the Supermarket pairs one order with one item

The Supermarket uses a **Join** step. Join waits until a set number of
entities (here, 2) carrying the same value of one chosen state, the **match
state**, are there. Then it replaces them with one combined entity.

Join does not look at entity types. If every order carried the same number,
it would happily pair two orders. So orders and items take numbered
**tickets** from two separate counters:

- At *Order Desk*, the model state `orders_seen` goes up by 1, and the
  order's own `pair_no` is set to it. The first order gets ticket 1, the
  second ticket 2, and so on.
- At *Receiving*, the model state `items_seen` does the same for items.

Ticket 7 then exists exactly twice: on the 7th order and on the 7th item, so
Join can only pair those two. Whichever arrives first waits in the
Supermarket. An item waiting there is **stock on the shelf**. An order
waiting there is a **backorder**: a customer waiting for stock.

Items are numbered inside *Receiving*, not on a connector, on purpose.
Entities made by a Split go straight to their destination and skip any
connector actions.

## Keeping count of stock

Two model states keep the count:

- `net_inventory`: items on the shelf minus orders waiting. It goes up by 1
  at Receiving and down by 1 at Order Desk. Below zero, customers are
  waiting.
- `inv_position`: net inventory plus the items already ordered from the
  supplier. The reorder check reads this one. If it read only the shelf,
  every order during the lead time would see low stock and order again.

At *Order Desk*, after lowering `inv_position` by 1, the model checks
`inv_position <= reorder_point`. When that is true, it creates one
Replenishment Order and adds 10 to `inv_position`, because 10 items are now
on order.

## Why these numbers

- Orders arrive about every 5 minutes and the lead time averages 45
  minutes, so about 9 orders arrive while a replenishment is on its way.
- The reorder point is 5, below those 9, so stock usually runs out before
  the delivery comes. That is deliberate: it leaves room to improve.
- The Supermarket has room for 100,000. Waiting items and waiting orders
  both take a place, and it must never fill up.

## What to expect when you run it

The model runs 24 hours, 10 times (replications).

- About **61%** of orders are served straight from stock
  (`filled_from_stock` ÷ `orders_seen`), between 55% and 70% across
  replications.
- `net_inventory` averages about 2, swinging from around +14 down to −16.
- About 29 replenishment orders go out each day.
- Every order is paired with exactly one item: the Customer Order and Item
  consumed counts match.

## Things to try

1. **Raise the reorder point to 10** (the starting value of
   `reorder_point`). About 88% of orders are now served from stock, and
   average net inventory rises to about 6.
2. **Raise it to 15.** About 98% are served from stock, with about 11 items
   on hand on average. The reorder point trades service against stock.
3. **Order 20 at a time.** Keep the reorder point at 5. Change the
   Supplier's Split count to 20, *and* the 10 in Order Desk's last step
   (the one that adds to `inv_position`) to 20: the two must match. About
   78% are served from stock, with about 15 replenishment orders a day
   instead of 29.

## Limits of this approach

- One product. A second product needs its own counters, inventory states
  and Join.
- The order quantity is written in two places (see Things to try, 3).
- The Join creates a new combined order, so the Customer Order *created*
  count includes those, and the time an order spends waiting for stock does
  not show as its time in the system. `filled_from_stock` is there to give
  you the fill rate directly.

Compare with the [Kanban supermarket](../supermarket-kanban/), which replaces
each item as it is taken.
