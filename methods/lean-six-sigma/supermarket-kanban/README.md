# Kanban supermarket

## What this model shows

A lean **supermarket** run by **kanban**: every item a customer takes sends
one card back to production, and production makes exactly one item to
replace it. The number of cards caps the stock. There is no reorder point
to set: the cards are the policy.

The model answers the kanban question: how many cards does it take for
customers to find an item waiting?

## How the model works

1. *Initial Stock* puts 10 items on the shelf at the start: one for each of
   the 10 kanban cards.
2. *Customers* send in a customer order about every 5 minutes.
3. *Order Desk* takes no time. It keeps the books for each order (see
   below) and sends one *Kanban Card* to *Production*.
4. *Production* makes one item at a time, taking 3 to 5 minutes each. Cards
   wait their turn. When an item is done, the card becomes the item (a
   Split into 1 changes its type) and goes to *Receiving*.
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

The model state `net_inventory` is items on the shelf minus orders waiting.
It goes up by 1 at Receiving and down by 1 at Order Desk. Below zero,
customers are waiting.

Because every order sends exactly one card back, items on the shelf plus
cards in production always add up to 10, less any orders waiting. That is
why `net_inventory` never goes above 10.

## Why these numbers

- Orders arrive about every 5 minutes and an item takes about 4 minutes to
  make, so Production is busy about 80% of the time. It keeps up on
  average, but a burst of orders builds a queue of cards.
- The 10 cards are the buffer that absorbs those bursts.
- The Supermarket has room for 100,000. Waiting items and waiting orders
  both take a place, and it must never fill up.

## What to expect when you run it

The model runs 24 hours, 10 times (replications).

- About **92%** of orders are served straight from stock
  (`filled_from_stock` ÷ `orders_seen`). Replications vary a lot, from 60%
  to 100%: a run with an unlucky burst of orders empties the shelf for a
  while.
- `net_inventory` averages about 7.
- Production is busy about 80% of the time.
- Every order is paired with exactly one item: the Customer Order and Item
  consumed counts match.

## Things to try

The number of cards is set in *Initial Stock*: change its **batch size**
and its **maximum entities** together.

1. **Use 5 cards.** About 78% of orders are served from stock, with about 2
   items on hand on average.
2. **Use 15 cards.** About 98% are served from stock, with about 12 items
   on hand. Each card buys service with stock.
3. **Slow Production down** to 4 to 6 minutes per item, with 10 cards.
   Production is now busy about 98% of the time and can barely keep up:
   only about 47% of orders are served from stock, and in a bad replication
   30 customers are waiting at once. More cards will not fix a process
   without spare capacity.

## Limits of this approach

- One product. A second product needs its own counters, inventory states
  and Join.
- The Join creates a new combined order, so the Customer Order *created*
  count includes those, and the time an order spends waiting for stock does
  not show as its time in the system. `filled_from_stock` is there to give
  you the fill rate directly.

Compare with the [Supermarket with a reorder point](../supermarket-reorder-point/),
which orders a batch from an outside supplier when stock runs low.
