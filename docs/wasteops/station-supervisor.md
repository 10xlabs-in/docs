# Your day: Station Supervisor

You get the day's runs out on time: crew checked in, each driver in a vehicle, runs generated and started. You run your
day from **Today**, in the order below.

## Before shift

1. **Check each person in as they arrive.** Under *Drivers and crew* each person has a card: choose their
   attendance, and for a driver at work the vehicle and its **start odometer** reading, then press **Check in** on that
   card. Pairings can stay the same as the previous day or change every day.

    [![Drivers and crew on Today, on a phone: a card per person with Attendance, Vehicle and Check in, and the Start shift bar at the bottom](img/supervisor-attendance.png){ .wo-shot loading=lazy style="max-width:360px" }](img/supervisor-attendance.png)

2. **Press Generate from schedules** under *Runs for the day*. Runs are not created on their own: do this every day.
   Pressing it twice is safe; it only adds what is missing.

    [![Runs for the day on a phone, with the Generate from schedules and Schedule run buttons](img/supervisor-generate-runs.png){ .wo-shot loading=lazy style="max-width:360px" }](img/supervisor-generate-runs.png)

3. **Fix every run under Runs not ready.** A run is not ready when it has no vehicle or driver, its vehicle is under
   maintenance, or its driver is on leave, absent or has an expired licence. Change the driver's vehicle on their card,
   or press **Reassign**.

    [![To do before the shift on a phone, then Runs not ready: each run marked No driver, with a Reassign button](img/supervisor-runs-not-ready.png){ .wo-shot loading=lazy style="max-width:360px" }](img/supervisor-runs-not-ready.png)

4. **Press Start shift** in the bar at the bottom once every card is ready. It shows how many are ready and what is
   still waiting (attendance, vehicles, readings). It starts every run whose vehicle has its driver and start reading,
   and locks the start readings.

!!! warning "Runs not generated"
    If you haven't generated the runs shortly before the shift (60 minutes by default), WasteOps raises a *Runs not
    generated* alert. It turns critical once the shift has started. Generating the runs clears it.

## In shift

1. **Start any run that didn't start with Start shift**, for example for a driver who arrived later, as its vehicle
   leaves.
2. **If a vehicle or driver drops out, Reassign the run.** A run's driver is the driver paired with its vehicle, so to
   give a vehicle another driver, change the pairing first.
3. **Watch for problems:** open alerts, vehicles whose GPS is offline or stale, and vehicles that need charging.

[![In shift on Today, on a phone: coverage so far, Needs you now, then a card for each run with its progress](img/supervisor-in-shift.png){ .wo-shot loading=lazy style="max-width:360px" }](img/supervisor-in-shift.png)

## Close day

Close day has one card per driver and vehicle. On each card, once the vehicle's runs are closed:

1. **Enter the closing odometer reading.**
2. **Check the trip sheet's figures** and tick *I checked these figures; sign as supervisor*. **View sheet** opens the
   full trip sheet.
3. **Press Close out.** It saves the reading, signs the trip sheet and checks the driver out, in that order.

When no readings, trip sheets or check-outs are left, press **Close shift** at the bottom to check yourself out.

[![Close day on Today, on a phone: the run still open, then a card per driver with the trip sheet's figures, the sign as supervisor tick and Close out](img/supervisor-close-day.png){ .wo-shot loading=lazy style="max-width:360px" }](img/supervisor-close-day.png)

The full list of the day's trip sheets, with their checks and signatures, is under **Reports → Trip sheets**:

[![Reports, Trip sheets: the day's totals and one row per vehicle with its signatures and Check column](img/trip-sheets-list.png){ .wo-shot loading=lazy }](img/trip-sheets-list.png)

Runs still open at the end of the day are closed by the operations manager.

## Also part of your job

- Add and update driver records under **HR → Drivers**: licence number and expiry, supervisor, shift.
- Record charging sessions for electric vehicles.
- Register vehicles, and open a maintenance work order when a vehicle breaks down. A vehicle under maintenance can't
  be scheduled.

## A run won't start?

| Cause | Fix |
| --- | --- |
| No run on the list | Press **Generate from schedules** |
| The route isn't scheduled today | Use **Schedule run** |
| The vehicle is under maintenance | Give the driver another vehicle on their card, or **Reassign** |
| Start shift is greyed out | Every card needs attendance, and each driver a vehicle and start reading. The bar says what is still waiting |
| The driver is on leave, absent or has an expired licence | Pair another driver with the vehicle, or **Reassign** |
| The run was cancelled, completed or closed | Ask the operations manager to reopen or reschedule it |
