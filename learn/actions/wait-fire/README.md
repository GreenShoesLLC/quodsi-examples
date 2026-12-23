# Wait and Fire: orders wait for the truck

## What this model shows

A small loading dock. Four orders arrive, ten minutes apart, and wait in
*Staging* for a truck. When the truck checks in at the *Gate*, every order
waiting at that moment is released together. The orders then go to
*Dispatch*, where they are packed and wait for the next scheduled departure.

The point of this model is the **named event**: a signal that the whole
model can hear. One step **fires** it, other steps **wait** for it, and the
two never have to be connected by an arrow.

## How the model works

1. *Orders Arrive* sends in one order every 10 minutes, four in total, at
   0, 10, 20 and 30 minutes.
2. Each order goes to *Staging* and waits for the event **Truck arrived**,
   for at most 25 minutes.
3. *Truck Arrives* sends in one truck at 12 minutes. The truck spends
   3 minutes at the *Gate* and then fires **Truck arrived**, at 15 minutes.
4. Released orders move to *Dispatch*. Packing takes 2 minutes, and then the
   order waits for the event **Departure**.
5. **Departure** is on a timer: it fires at 18 minutes and then every
   20 minutes (18, 38, 58). Each time, every packed order leaves.

## How an event works

Think of an event as a bell. An event has a name and nothing else: no
queue, no capacity, no memory.

- A **Fire** step rings the bell. It takes no time.
- A **Wait** step holds an entity until the bell next rings. Everyone
  waiting leaves at that moment, in the order they started waiting.
- A **timer** rings the bell by itself, on a fixed interval, with no entity
  involved.

A ring is **not remembered**. An order that starts waiting just after the
bell rang has missed it, and waits for the next ring. That is why the third
and fourth orders in this model never hear the truck: it fired at 15, and
they arrive at 20 and 30.

A Wait step can have a **time limit**. When the limit runs out, the entity
stops waiting and carries on with its next step. Here the limit is
25 minutes, so the two late orders give up at 45 and 55 and go on to
*Dispatch* without the truck.

## Seeing the events in the model

1. Click an empty part of the canvas, so the model itself is selected.
2. Open the **Events** tab. It lists **Truck arrived** (fired by steps) and
   **Departure** (on a timer), and where each one is used.
3. Click *Staging*, open its **Actions** tab and switch to the **Recipe**
   view. You'll see *Wait until Truck arrived fires*, with its time limit.
4. Click *Gate* the same way to see the *Fire* step.

## What to expect when you run it

| Order | Arrives | Leaves Staging | Why | Leaves the model |
|---|---|---|---|---|
| First | 0 | 15 | the truck fired | 18 |
| Second | 10 | 15 | the truck fired | 18 |
| Third | 20 | 45 | the time limit ran out | 58 |
| Fourth | 30 | 55 | the time limit ran out | 58 |

- All four orders and the truck finish.
- An order spends **23 minutes** in the model on average, and **21** of
  those are spent waiting for an event. Only 2 minutes are real work.
- In the results, that waiting has its own line, **waiting for an event**.
  It is kept apart from waiting for a resource, because nothing here is
  short of staff or equipment. The orders are waiting for something to
  happen.
- No order ever queues. *Staging* and *Dispatch* each hold up to ten
  orders, and a waiting order keeps its place while it waits.

## Things to try

1. **Make the truck late.** Select *Truck Arrives* and change its start
   delay from 12 minutes to 22. The truck now fires at 25, in time for the
   first three orders, which all leave at 38. The fourth still misses it
   and leaves at 58. The first order's time limit also ends at 25, the very
   moment the truck fires. When the two happen together, the event wins.
2. **Take away the time limit.** In *Staging*, remove the time limit from
   the Wait step. The third and fourth orders now wait for a truck that
   never comes. Only two orders finish, and two are still in the model when
   the run ends. A Wait with no time limit, on an event that might not fire
   again, is the usual way a model gets stuck.
3. **Send departures more often.** On the Events tab, edit **Departure**
   and change *Every* from 20 minutes to 10. Departures now go at 18, 28,
   38, 48 and 58, so the third order leaves at 48 and not 58. The fourth
   still leaves at 58, because it is not packed until 57.
4. **Send a second truck.** Select *Truck Arrives* and change its maximum
   from 1 truck to 2. The second truck arrives 20 minutes after the first
   and fires at 35, which releases the third and fourth orders well before
   their time limits. All four orders are gone by 38, and the average time
   in the model falls from 23 minutes to 13.
