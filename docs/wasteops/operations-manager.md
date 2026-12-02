# Your day: Operations Manager

You keep the project's collection on track during the day and close it out properly at the end. Only you can close
runs; the supervisor gets them started.

## Start of day

1. Open **Today**. Check that the supervisor has generated the day's runs, then look at *Runs not ready*, late starts
   and open alerts for your project.

    [![Today on a phone during the shift: coverage so far, Needs you now, then the day's runs with Close as completed](img/manager-today.png){ .wo-shot loading=lazy style="max-width:360px" }](img/manager-today.png)

## During the shift

1. Follow progress in **Live tracking** and **Collection → Daily operations**.

    [![Collection, Daily operations: coverage figures and one row per route run with its progress](img/manager-daily-operations.png){ .wo-shot loading=lazy }](img/manager-daily-operations.png)

2. **Reassign a run** when its vehicle or driver drops out.
3. **Open a run** to see which streets are complete and to record household outcomes: collected, unavailable,
   inaccessible, skipped or rescheduled.

    [![Street completion on a run: each street with served, failed and pending households, its GPS trace and whether it is complete](img/manager-street-completion.png){ .wo-shot loading=lazy }](img/manager-street-completion.png)

4. Keep an eye on charging (**Charging stations → Station board**) and on vehicles under maintenance.

## Close of day

1. **Close the runs still open:** open the run, then **Close as completed** or **Mark incomplete** with a reason.

    [![A run page: Close as completed and Mark incomplete at the top right, above the run's figures](img/manager-run-close.png){ .wo-shot loading=lazy }](img/manager-run-close.png)

2. **Review coverage** under **Collection → Household coverage**, filtered to *Pending* or *Failed* households, to find the ones
   that still need a visit.

    [![Household coverage filtered to Pending: each household still to visit, with its route run and vehicle](img/manager-coverage.png){ .wo-shot loading=lazy }](img/manager-coverage.png)

3. **Check the trip sheets.** The *Check* column flags a sheet with no GPS data, a trip that didn't reach a ramp, or
   no driver (**Reports → Trip sheets**). If the GPS got a trip wrong, use **Correct** on it, with a reason. Then sign.

    [![A trip sheet laid out like the paper logbook page, with a warning that a trip didn't reach a ramp and a Sign button in each signature box](img/manager-trip-sheet.png){ .wo-shot loading=lazy }](img/manager-trip-sheet.png)

!!! note "Signed means fixed"
    Once anyone signs a trip sheet its figures are frozen. **Reopen** removes the signatures so it can be changed
    again.

## What you don't do here

- Shifts and leave are read-only for you; HR approves leave.
- Routes, schedules, wards, streets and households are set up by the project manager or the 10xLabs team.

## Terms you'll see

| Term | Meaning |
| --- | --- |
| Route run | One route, on one date, in one shift, with a vehicle and driver |
| Served | A household with *Collected* recorded that day |
| Failed | The latest outcome was *Unavailable* or *Inaccessible* |
| Pending | Scheduled, with nothing recorded yet |
| Coverage | Served households ÷ scheduled households |
| Street completion | Enough households on the street served and, if your project uses it, the vehicle's GPS trail passed near the street |
| Late start | A run still not started after its shift start plus the grace minutes |
