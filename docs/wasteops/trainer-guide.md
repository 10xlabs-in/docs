# For trainers

Our team's notes for running the first week: the training plan, setting up the two logins, a checklist and the
questions still open. The users don't need this page.

## Training plan

| Session | Length | Who | Covers |
| --- | --- | --- | --- |
| 1. Welcome and first sign-in | 45 min | Both users | [1. Sign in](sign-in.md), [2. Find your way around](navigation.md), [3. Today](today.md) |
| 2. Your day, hands-on | 90 min | Each user separately | [Their role's page](station-supervisor.md), on staging or practice data |
| 3. Alerts, the assistant and reports | 45 min | Both users | [6. Alerts, the assistant and reports](alerts-assistant.md), [7. Rules to remember](rules.md) |
| 4. Shadowed live day | 1 working day | Each user, trainer on call | They run a real day; review it at close of day |
| 5. Week-one review | 30 min | Both users and trainer | [8. If something goes wrong](troubleshooting.md), open questions, sign-off on the checklist |

Rules worth repeating in every session:

- A household counts as served only when *Collected* is recorded. GPS never counts as collection.
- Runs are not created on their own. Someone presses **Generate from schedules** every day.
- The supervisor closes runs and signs trip sheets. Only the operations manager reopens or cancels a run and corrects a trip sheet.

## Creating the two logins

1. Employee logins are made on the employee record: **HR → Employees**, open the person, turn on **Login access**,
   pick the scope (their project), enter an initial password and save.
2. The password needs at least 10 characters, with letters and digits. Share it privately, never in a group chat.
3. The designation sets the role, and the role sets what they can do. A lost password: **Reset password** on the
   employee; it also signs them out everywhere.
4. Leadership logins (Managing Director, Director, Regional Head) are not employees: **Administration → Admin
   accounts**.

| User | Designation → role | Can | Can't |
| --- | --- | --- | --- |
| Operations manager | Operational Manager → Operations Management | Run the project's collection, reopen or cancel runs, sign and correct trip sheets, charging stations, vehicles and drivers, reports and CSV exports | Create routes or areas, approve leave, see History |
| Station supervisor | Supervisor → Station Operations | Assign drivers and vehicles, check drivers in, generate, start and close runs, sign trip sheets and close out, driver and vehicle records, charging, maintenance, reports and CSV exports | Reopen or cancel runs, correct trip sheets, see History |

## Checklist

**Before session 1**

- [ ] Each user's designation, role and project confirmed
- [ ] Project, divisions, wards, streets and households loaded
- [ ] Routes and schedules set up; vehicles registered and linked to their GPS devices
- [ ] Drivers and shifts entered under HR
- [ ] Both logins created and passwords shared privately
- [ ] Each user's preferred language noted
- [ ] The environment is up for the session time

**During week one**

- [ ] Both users signed in and set their language
- [ ] Each user ran their day once with a trainer watching
- [ ] Each user ran one live day on their own
- [ ] Each user opened Help, acknowledged an alert and asked the assistant a question
- [ ] Week-one review held; questions logged

## Open questions

- Which project is each user scoped to, and does the supervisor's station also have a Fleet Manager?
- Which environment do they use? Staging starts on demand, stops itself 90 minutes after starting, keeps 1 day of
  backups and isn't production-certified. A live day needs it up all working day, or production.
- Who is the customer's support contact, and how do users reach ours (phone, email, WhatsApp)?
- Is GPS live for their vehicles, or will coverage rely on recorded collection only at first?
- Do the supervisor's vehicles report an odometer, or will start and closing readings be typed in by hand?
- Should we turn on the assistant's WhatsApp and SMS access for them?
- Who on our team resets passwords when a user is locked out?
