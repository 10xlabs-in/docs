# For trainers

This page is for the team training new WasteOps users. It covers the training plan, setting up logins, and a checklist
for the first week. The other pages in this guide are what the users themselves read.

The first customer has one Operational Manager and one Station Supervisor. Train the supervisor on
[Your day: Station Supervisor](station-supervisor.md) and the operations manager on
[Your day: Operations Manager](operations-manager.md).

## Training plan

| Session | Length | Who | Covers |
| --- | --- | --- | --- |
| 1. Welcome and first sign-in | 45 min | Both users | [Getting started](getting-started.md), [Finding your way around](navigation.md), the Help panel, language |
| 2. Role track, hands-on | 90 min | Each user separately | Their role's page, on real or practice data |
| 3. Reports, alerts and the assistant | 45 min | Both users | [Reports, alerts and the assistant](reports-alerts-assistant.md), [Good to know](good-to-know.md) |
| 4. Shadowed live day | 1 working day | Each user, trainer on call | They run a real day; the trainer reviews it at close of day |
| 5. Week-one review | 30 min | Both users and trainer | [Troubleshooting and FAQ](faq.md), open questions, sign-off on the checklist |

Point users to the built-in guide from day one: **Help** in the top bar, or **?**, on any page. It stays in step with
the app.

**Pages to show in session 1**

- **Today**: the day's work in three phases, *Before shift*, *In shift* and *Close day*. It opens on the phase that fits
  the time of day and shows how many items are left in each.
- **Overview**: the key figures for the project. Click any card or chart to open the page behind it.
- **Live tracking**: every vehicle on a map, updated live, with its status.
- **Alerts**: problems raised automatically every minute, by severity.
- **Help → User guide**: a guide to every page the user can open.

**Rules worth repeating**

- A household counts as served only when *Collected* is recorded. Driving past it is never enough.
- A street is complete when enough households are served and, if configured, the vehicle's GPS trail passed near it.
- Scheduling refuses vehicles under maintenance, drivers on leave and double bookings.
- Every change, export and sign-in is recorded with who did it. These two roles don't see that history themselves, but
  administrators do. Tell users up front: it protects them as much as the company.

## Creating the logins

Users can't sign themselves up and there is no "forgot password" link: an administrator creates each login and sets an
initial password.

1. Employee logins are created on the person's employee record: **HR → Employees**, open the employee, turn on
   **Login access**, pick the scope (their projects, their region, or a chosen list), enter an initial password and
   save.
2. Leadership logins (Managing Director, Director, Regional Head) are not employees: create them under
   **Administration → Admin accounts**.
3. The initial password needs at least 10 characters, with letters and digits. Share it with the user privately, never
   in a group chat.
4. Check the designation: it decides the role, and the role decides what the user can do. Drivers have no login.

When a user is locked out or loses their password, an administrator uses **Reset password** on their employee (or
admin account). That also signs them out everywhere.

| User | Designation → role | Lands on | Can | Can't |
| --- | --- | --- | --- | --- |
| Operations manager | Operational Manager → Operations Management | Today | Run the project's collection, close runs, sign and correct trip sheets, manage charging stations, oversee vehicles and drivers, reports and CSV exports | Create routes or areas, approve leave, see History |
| Station supervisor | Supervisor → Station Operations | Today | Crew attendance, a vehicle for each driver, generate, assign and start runs, driver and vehicle records, charging, maintenance, sign trip sheets, reports and CSV exports | Close runs, correct trip sheets, see History |

## Trainer checklist

**Before session 1**

- [ ] Confirm each user's designation, role and scope (project or region)
- [ ] Customer's project, divisions, wards, streets and households loaded (CSV or KML import)
- [ ] Routes and recurring schedules set up; vehicles registered and linked to their GPS devices
- [ ] Drivers and shifts entered under HR
- [ ] Both logins created and initial passwords shared privately
- [ ] Each user's preferred language noted
- [ ] The environment is up for the session time (see open questions)

**During week one**

- [ ] Both users signed in and set their language
- [ ] Each user completed their role track once with a trainer watching
- [ ] Each user ran one live day on their own (shadowed)
- [ ] Each user opened Help, ran a report and acknowledged an alert
- [ ] Week-one review held; questions logged

## Open questions

- Which project is each user scoped to, and does the supervisor's station also have a Fleet Manager (who then handles
  vehicles)?
- Which environment do they use? Today's staging is a low-cost beta that starts on demand, stops itself 90 minutes
  after starting, keeps only 1 day of backups and is not production-certified. It needs to run reliably through
  working hours, or a production environment is needed, before a live day.
- Who is the customer's support contact, and how do users reach ours (phone, email, WhatsApp)?
- Is GPS live for their vehicles (push provider set up), or will coverage rely on recorded collection events only at
  first?
- Should the assistant's WhatsApp and SMS access be turned on for them?
- Who on our team resets passwords when a user is locked out?
