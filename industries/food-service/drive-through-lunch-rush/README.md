# Drive-through lunch rush: cars that drive past the line

## What this model shows

A fast-food drive-through at lunch. Cars pull in, order and pay at the order
point, then collect their food at the pickup window. Cars arrive faster than
the drive-through can serve them, so the lane fills up. When a driver sees
the lane is long, they often don't join it: most **park and walk in**
instead.

The point of this model is **balking**, Quodsi's name for an arrival that
looks at the line and decides not to join it, and the **balk outlet**, a
separate way to go for the ones who turned away.

Balking is a preview feature. To see and edit it, turn on **Preview
features → Balking** in Settings and use the Intermediate view or above.

## How the model works

1. *Cars* arrive about every 0.8 minutes, at random (exponential), about 75
   an hour.
2. At *Order and Pay*, cars wait in a lane with room for 12. Taking an
   order takes 0.5 to 1.5 minutes, most often 0.8.
3. At the *Pickup Window*, handing out the food takes 0.5 to 1.8 minutes,
   most often 0.9. Only 3 cars fit between the order point and the window.
   When that stretch is full, a car that has ordered waits at the order
   point, and the cars behind it wait too.
4. Cars that turn away go to the *Walk-in Counter*. Two staff members serve
   them there, in 1.5 to 4.5 minutes, most often 2.5.
5. The run is 2 hours, the lunch rush, repeated 10 times.

## The balking rule

Open *Order and Pay*. On its **Basic** tab, open **Advanced**. The rule
sits right under **Inbound Queue Capacity**:

- **Turn away arrivals: When the line is at least 6.** A driver who finds 6
  or more cars already waiting to order thinks about turning away. The car
  being served at the order point doesn't count.
- **Chance: 80%.** Of those drivers, 8 in 10 turn away. The other 2 are
  hungry enough to join the lane anyway.
- **Then goes to: Park and walk in.** The ones who turn away go to the
  *Walk-in Counter*.

The rule is checked once, when the car reaches the lane. A driver who joins
stays in line, however slowly it moves. To have waiting drivers give up as
well, add reneging.

## The balk outlet

*Park and walk in* is a **balk outlet** of *Order and Pay*: a named way to
go used only by cars that turned away. On the activity's **Routing** tab,
the connector to the walk-in counter sits under *Park and walk in*, not
under **When finished**, so cars that ordered never go there. In draw.io the
connector is drawn dotted.

A car that turns away never enters *Order and Pay*, so it never counts in
that activity's throughput or waiting time.

## What to expect when you run it

Averages over the 10 replications:

- The order point is busy about 97% of the time and the pickup window about
  98%. The drive-through is at its limit.
- About **22 cars a lunch rush turn away** at *Order and Pay*, about 14% of the
  cars that reached it. These are the activity results' **Turned away** and
  **Share turned away** columns.
- The *Walk-in Counter* serves almost all of them, so the shop keeps those
  customers. The entity results' **Turned away** count is 0: it counts only
  arrivals that turned away and left the model, and none did here.
- A car that uses the drive-through spends about 11 minutes in it.

## Things to try

1. **Lose the customers instead.** Delete the connector to the *Walk-in
   Counter*, or set **Then goes to** to "Leaves the model". About the same
   20 or so cars turn away, but now they drive off. The entity results'
   **Turned away** count and the scenario's **Total turned away** show the
   lost customers.
2. **Make drivers pickier.** Change "When the line is at least" from 6 to 4.
   About 30 cars turn away, and the cars that join wait less: about 8
   minutes in the drive-through instead of 11.
3. **Turn away only when it's full.** Choose **When the line is full**. Now
   a driver turns away only when all 12 places in the lane are taken. About
   18 turn away, but the cars that join spend about 14 minutes in the lane.
4. **Add a second pickup window.** Set the *Pickup Window*'s capacity to 2.
   The time in the drive-through drops from about 11 minutes to about 5,
   but about 21 cars still turn away. The order point is still the limit.
5. **Add a second order point too.** Set *Order and Pay*'s capacity to 2.
   With only the order point doubled, almost no one turns away, but the line
   moves to the single pickup window: about 16 minutes in the drive-through.
   With both doubled, no one turns away and a visit takes about 2.5 minutes.

## Run it from the command line

```
quodsi model validate model.json
quodsi run model.json
```

Needs an engine with balking (model schema 2027.10.01).
