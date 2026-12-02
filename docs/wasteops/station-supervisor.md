# Your day: Station Supervisor

You get the day's runs out on time: crew marked, each driver in a vehicle, runs generated and started. You run your
day from **Today**, in the order below.

## Before shift

1. **Mark the crew.** Tap each driver's attendance status. A driver marked absent loses their vehicle.
2. **Give each driver a vehicle** on the board, then press **Save** once. Pairings can stay the same or change every
   day. Pick a later date to plan ahead.

    [![Attendance and vehicles on Today, on a phone: Same vehicles as previous day and Save at the top, then Present, Late, Half day and Absent and a vehicle for each person](img/supervisor-attendance.png){ .wo-shot loading=lazy style="max-width:360px" }](img/supervisor-attendance.png)

3. **Press Generate from schedules** under *Runs for the day*. Runs are not created on their own: do this every day,
   after pairing drivers and vehicles. Pressing it twice is safe; it only adds what is missing.

    [![Runs for the day on a phone, with the Generate from schedules and Schedule run buttons](img/supervisor-generate-runs.png){ .wo-shot loading=lazy style="max-width:360px" }](img/supervisor-generate-runs.png)

4. **Fix every run under Runs not ready.** A run is not ready when it has no vehicle or driver, its vehicle is under
   maintenance, or its driver is on leave, absent or has an expired licence.

    [![To do before the shift on a phone, then Runs not ready: a run marked No driver, with a Reassign button](img/supervisor-runs-not-ready.png){ .wo-shot loading=lazy style="max-width:360px" }](img/supervisor-runs-not-ready.png)

!!! warning "Runs not generated"
    If you haven't generated the runs shortly before the shift (60 minutes by default), WasteOps raises a *Runs not
    generated* alert. It turns critical once the shift has started. Generating the runs clears it.

## In shift

1. **Press Start** on each run as its vehicle leaves.
2. **If a vehicle or driver drops out, Reassign the run.** A run's driver is the driver paired with its vehicle, so to
   give a vehicle another driver, change the pairing first.
3. **Watch for problems:** open alerts, vehicles whose GPS is offline or stale, and vehicles that need charging.

[![In shift on Today, on a phone: coverage so far, Needs you now, then a card for each run with its progress](img/supervisor-in-shift.png){ .wo-shot loading=lazy style="max-width:360px" }](img/supervisor-in-shift.png)

## Close day

1. **Sign the trip sheets** as supervisor: on Today under *Trip sheets to sign*, or under **Reports → Trip sheets**.
2. **Check that your crew has checked out.** *Crew still checked in* lists anyone who hasn't, with a **Check out** button.

[![Close day on Today, on a phone: what's left to close, the run still open, and Trip sheets to sign with a Sign as supervisor button](img/supervisor-close-day.png){ .wo-shot loading=lazy style="max-width:360px" }](img/supervisor-close-day.png)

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
| The vehicle is under maintenance | Give the driver another vehicle on the board, or **Reassign** |
| The driver is on leave, absent or has an expired licence | Pair another driver with the vehicle, or **Reassign** |
| The run was cancelled, completed or closed | Ask the operations manager to reopen or reschedule it |
