# Coffee shop morning rush: customers who give up

## What this model shows

A coffee shop during the morning rush. Commuters and regulars join one line
to order, and two baristas make the drinks. The line moves slower than people
arrive, so it grows, and some customers **give up**: they've waited as long as
they're willing to, and they leave the line.

The point of this model is **reneging**, Quodsi's name for an entity giving up
while it waits, and the **renege outlet**, a separate way out for the ones who
gave up.

Reneging is a preview feature. Turn on **Preview features → Reneging** in
Settings, and use the Intermediate view or above, to see and edit it.

## How the model works

1. *Commuters* arrive about every 1.4 minutes and *Regulars* about every 4
   minutes (both at random, exponential).
2. Each customer arrives with a **Patience** state: 4 minutes for a commuter,
   12 for a regular. It's set by the generator's **initial states**.
3. At *Order and Wait for Drink*, customers wait in a line of up to 20. A
   barista makes each drink in 1.5 to 4.5 minutes, most often 2.5. There are 2
   baristas.
4. A customer still waiting when its patience runs out gives up.
5. The run is 3 hours, the morning rush, repeated 10 times.

## The two triggers

Open *Order and Wait for Drink* and its **Reneging** tab. It has two triggers,
and both read their patience **from a state**: the customer's own *Patience*.

1. **40% chance → Grab and go.** The customer goes to the *Grab-and-Go
   Fridge*, grabs a bottle and pays, in about half a minute.
2. **Otherwise → leaves the model.** The customer walks out.

Both run out at the same moment, so the **list order** decides: the first
trigger is asked first. If its 40% draw fails, the second one takes the
customer.

## The renege outlet

*Grab and go* is a **renege outlet** of *Order and Wait for Drink*: a named
way out used only by customers who gave up. On the activity's **Routing** tab,
the connector to the fridge sits under *Grab and go*, not under **When
finished**, so customers who got their drink never go to the fridge. The
connector is drawn dashed.

A customer who gives up lets go of its place in line at once, so the next
customer moves up.

## What to expect when you run it

Averages over the 10 replications:

- The baristas are busy about 96% of the time.
- About **45 customers a morning give up** in the line, about 26% of those
  whose wait there ended.
- About 28 of them walk out (the entity results' **Gave Up** count, all
  commuters). The other 17 or so go to the fridge.
- **No regular gives up.** Their 12 minutes of patience outlast the line.

The Gave Up, Gave Up Share and Wait Before Giving Up columns are on the
activity results.

## Things to try

1. **Add a third barista.** Set the Barista's capacity to 3, and the
   activity's capacity to 3 so a third drink can be made at once. Give-ups
   fall from about 45 a morning to about 10, and walk-outs from about 28 to
   about 6. Is the extra barista worth the customers it keeps?
2. **Make commuters more patient.** Change the *Commuters* generator's
   initial *Patience* from 4 to 6, and watch how many still walk out.
3. **Swap the trigger order.** Move the second trigger up. Now every customer
   whose patience runs out walks out, and nobody goes to the fridge: the
   first trigger always passes, so the 40% one is never asked.
4. **Give up at the step instead.** In the Advanced view, turn reneging off
   on the activity and turn on **Give up waiting** on the *Make drink* step.
   Give the activity a capacity of 20, so customers get inside and wait
   there for a barista. The same customers give up, but the results count
   them differently: on the *Barista* requirement, and in the activity's
   **Gave Up at a Step**, not its Gave Up.

## Run it from the command line

```
quodsi model validate model.json
quodsi run model.json
```

Needs an engine with reneging (model schema 2027.09.01).
