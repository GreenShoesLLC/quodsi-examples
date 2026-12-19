# Tripwires: open a lane when the line gets long

## What this model shows

A supermarket over an eight-hour day. Customers come in all day, and a lunch
rush arrives after three hours. There are up to six checkout lanes, but the
store doesn't keep them all open. Two **Tripwires** watch the line instead:
one opens a lane when the line gets long, and the other closes one when the
line clears.

The point of this model is that **capacity can follow a policy**. A fixed
number of lanes is either too few for the rush or too many for the quiet
hours. A Tripwire lets the model test the rule a manager would actually use:
open a lane when there are more than three people per lane, close one when
there is less than one.

## How the model works

1. *Customers Arrive* sends in a customer about every 1.5 minutes, all day
   (random, exponential).
2. *Lunch Rush* starts after 3 hours and sends in 96 more customers, about
   one every 1.25 minutes, so the rush lasts about two hours.
3. Every customer goes to *Checkout*. Scanning takes 2 to 6 minutes, usually
   3 (triangular).
4. *Checkout* has no fixed capacity. It **follows the State** `open_lanes`:
   however many lanes are open is how many customers it serves at once.
5. `open_lanes` starts at 2, and can go no lower than 1 and no higher than 6.
6. Two Tripwires change `open_lanes`:
   - **Open a lane** watches the line at *Checkout*, per `open_lanes`. When
     it goes above 3, it adds 1 to `open_lanes`.
   - **Close a lane** watches the same thing. When it goes below 1, it
     subtracts 1 from `open_lanes`.

## How a Tripwire works

A Tripwire watches one number and does something when that number crosses
a line.

- It watches either a State or the line at an activity. Here it watches the
  line **per** `open_lanes`: eight people waiting with two lanes open reads
  as 4.
- When the number crosses its **threshold**, the Tripwire **trips** and runs
  its actions straight away: here, adding or subtracting a lane.
- It then waits until the number is back on the other side of the threshold
  before it can trip again. Opening a lane drops the line per lane at once,
  so in a big rush **Open a lane** can trip again and again, one lane at a
  time, up to the highest value of 6.
- The **gap** between 1 and 3 is what stops lanes opening and closing on
  every customer.

Every Tripwire is checked when the run starts. At time 0 there is no line,
which is less than 1 per lane, so **Close a lane** trips at once and the
store opens with a single lane. The first customers then build a line, and
lanes open as it grows.

## Seeing the Tripwires in the model

Tripwires and State limits are in the **Advanced** view.

1. Click an empty part of the canvas, so the model itself is selected.
2. Open the **Tripwires** tab. Each Tripwire reads as a sentence, with an
   **On** switch.
3. Open the **States** tab. `open_lanes` shows *1 to 6*, its lowest and
   highest value.
4. Click *Checkout*. Its capacity is set to **Follow a State**, with
   `open_lanes` picked.

## What to expect when you run it

The figures are averages over the model's 10 replications. Each replication
draws different arrival and scan times, so a single run will differ a little.

- About **409 customers** are served.
- A customer waits **6.8 minutes** in line on average, and spends
  10.5 minutes in the store.
- On average **3.0 lanes** are open. Every lane count from 1 to 6 is used.
- **Open a lane** trips about 29 times and **Close a lane** about 25 times.
  The **Tripwires** results table lists each one's trips and when it first
  and last tripped. The **States** results show `open_lanes`: its average,
  lowest and highest value.

## Things to try

1. **Compare with fixed staffing.** On the **Tripwires** tab, switch both
   Tripwires off. Nothing changes the lanes now, so there are 2 all day.
   The line never recovers: customers wait **78 minutes** and only 259 are
   served. Now raise the starting value of `open_lanes` on the **States**
   tab and run it again for each number of fixed lanes:

   | Fixed lanes | Average wait |
   |---|---|
   | 3 | 40 minutes |
   | 4 | 12.6 minutes |
   | 5 | 3.7 minutes |
   | 6 | 0.5 minutes |

   The policy averages 3.0 lanes and does better than 4 fixed lanes. To beat
   it with fixed staffing, you need 5 lanes open all day.
2. **Open a lane sooner.** Edit **Open a lane** and change its threshold
   from 3 to 2. The wait falls to **5.1 minutes** with the same 3.0 lanes on
   average. The cost is churn: lanes open or close about 114 times a day,
   one change every four minutes, against 49 before. A policy that looks
   cheap on paper can be one your staff can't follow.
3. **Fewer checkouts.** On the **States** tab, change the highest value of
   `open_lanes` from 6 to 4. Through the rush the line stays above 3 per
   lane with all four lanes open, so **Open a lane** stays tripped and
   there is nothing more it can do. The wait rises to **17.4 minutes**.
4. **Open two lanes at a time.** Edit **Open a lane** and change its action
   to add 2. The wait drops slightly to **6.2 minutes**, but **Close a lane**
   now trips about 49 times: the extra lane often isn't needed and closes
   again soon after.

To sweep any of these in one study, mark them as levers on the model's
**Levers** tab: each Tripwire has rows for On and Threshold, and
`open_lanes` has rows for its starting, lowest and highest value.
