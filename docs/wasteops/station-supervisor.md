# 4. Station Supervisor: your day

Your job is to get the day's runs out on time: crew checked in, each driver in a vehicle, runs created and started,
and the day closed out.

## Before shift

1. **Check each person in as they arrive.** Under *Drivers and crew*, each person has a card. Choose their
   attendance; for a driver at work, also choose the vehicle and type its **start odometer** reading. Then press
   **Check in** on that card.

    [![Drivers and crew on Today: a card per person with Attendance, Vehicle and Check in; the bar at the bottom shows 0 of 4 ready and Start shift](img/sup-check-in.png){ .wo-shot loading=lazy style="max-width:300px" }](img/sup-check-in.png)

2. **Press Generate from schedules** under *Runs for the day*. Runs are never created on their own, so do this every
   day. Pressing it twice is safe: it only adds what is missing.

    [![Runs for the day, with Generate from schedules and Schedule run](img/sup-generate.png){ .wo-shot loading=lazy style="max-width:300px" }](img/sup-generate.png)

3. **Fix every run under Runs not ready.** A run is not ready when it has no driver or vehicle, its vehicle is under
   maintenance, or its driver is absent, on leave or has an expired licence. Change the driver's vehicle on their
   card, or press **Reassign** on the run.

    [![To do before the shift, then Runs not ready: each run marked No driver, with a Reassign button](img/sup-runs-not-ready.png){ .wo-shot loading=lazy style="max-width:300px" }](img/sup-runs-not-ready.png)

4. **Press Start shift** in the bar at the bottom once every card is ready. The bar shows what is still waiting
   (attendance, vehicles, readings). Start shift starts every run whose vehicle has its driver and start reading.

!!! warning "Runs not generated"
    If the runs aren't created shortly before the shift, WasteOps raises a *Runs not generated* alert, and it turns
    critical once the shift starts.

## In shift

1. **Start any run that Start shift didn't**, for example a driver who arrived late, as the vehicle leaves.
2. **If a vehicle or driver drops out, press Reassign** on the run.
3. **Watch Needs you now:** runs needing attention, open alerts, vehicles whose GPS isn't reporting, and chargers.

[![In shift on Today: coverage so far, Needs you now, and a card for each run with its progress](img/sup-in-shift.png){ .wo-shot loading=lazy style="max-width:300px" }](img/sup-in-shift.png)

## Close day

Close day has one card per driver and vehicle. Once the vehicle's runs are closed:

1. **Type the closing odometer reading.**
2. **Check the trip sheet's figures** and tick *I checked these figures; sign as supervisor*. **View sheet** opens the
   full trip sheet.
3. **Press Close out.** It saves the reading, signs the trip sheet and checks the driver out, in that order.

When no readings, trip sheets or check-outs are left, press **Close shift** at the bottom to check yourself out. Runs
still open at the end of the day are closed by the operations manager.

[![Close day on Today: the run still open, then a card per driver with the trip sheet figures, the sign-as-supervisor tick and Close out](img/sup-close-day.png){ .wo-shot loading=lazy style="max-width:300px" }](img/sup-close-day.png)

**Also part of your job:** keep driver records up to date (**HR → Drivers**: licence and its expiry), record charging
sessions, and open a maintenance work order when a vehicle breaks down.
