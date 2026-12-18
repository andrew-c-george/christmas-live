# christmas-live

Live Christmas service attendance for Southeast Christian Church, as a Tableau
dashboard extension. Hosted on GitHub Pages, read by a .trex in the
**Christmas Attendance Live** workbook.

Built to the Student Vitals pattern: off-canvas crosstab feed worksheets,
one full-canvas extension zone, summary data API only, no `<permissions>`
block in the manifest.

---

## Repo contents

| File | What it is |
|---|---|
| `index.html` | The whole extension. Markup, styles and script in one file. |
| `christmas-live.trex` | The manifest. Add this to the dashboard in Tableau Desktop. |
| `tableau.extensions.1.latest.min.js` | **Not in this repo. Copy it in.** |

Copy `tableau.extensions.1.latest.min.js` from the `yoy-attendance` repo into
the root of this one, beside `index.html`. The extension loads it from `./`
rather than a CDN, so that a network hiccup on Christmas Eve cannot take the
board down.

## Setup, in order

1. Copy in `tableau.extensions.1.latest.min.js`.
2. Push to `main` and turn on GitHub Pages, serving from the root of `main`.
3. Confirm `https://andrew-c-george.github.io/christmas-live/index.html` loads
   and shows "Connecting to the dashboard." Outside Tableau that message is
   correct and is as far as it gets.
4. Add `https://andrew-c-george.github.io/christmas-live/` to the Tableau Cloud
   extension safe list, Settings, Extensions, with full data access NOT required.
5. In Tableau Desktop, drop the Extension object on the dashboard, choose
   **Access Local Extensions**, and point it at `christmas-live.trex`.

## Required worksheets

Both must sit on the same dashboard as the extension, floating, off canvas at
**x = -571429**. The names are matched exactly and are case sensitive.

### `feed_live_service`

From `Tableau_ChristmasAttendance_LiveFeed`.

Rows: `SeasonLabel`, `SeasonYear`, `ServiceDate`, `ServiceDayAbbrev`,
`ServiceTime`, `IsCentralTime`, `CampusId`, `CampusName`

Measures: `AdultInPerson`, `AdultOnline`, `KidsCheckedIn`, `EarlyChildhood`,
`Elementary`, `KidsVolunteers` as SUM; `ReportedAdult`, `ReportedKids`,
`WorshipSoftCap`, `WorshipFirmCap` as **MAX**.

Caps are MAX, never SUM. They are a per-service seat count and the room is
reused each service, so summing them invents seats.

### `feed_live_schedule`

From `Tableau_ChristmasServiceSchedule`, filtered to the current season.

Rows: `SeasonYear`, `CategoryGroup`, `ServiceDate`, `ServiceDayAbbrev`,
`ServiceTime`, `IsCentralTime`, `ScheduleName`

This is the scaffold. Without it, a service that has not happened yet is simply
absent and the board shows 11 services on a 16 service night with nothing to
say the rest are coming.

`ServiceTime` is the join key between the two sheets. Both views build it with
the same expression, so if a value appears in one and not the other, something
has changed in `Tableau_ChristmasAttendance` and that service will read
"To come" forever.

## The data source must be LIVE

Not an extract. The extension polls every 60 seconds and calls `refreshAsync`
on each data source before re-reading, but it can only ever see what the source
has. An extract on an hourly schedule makes the whole board a lie.

Switch it back to an extract after the 26th.

## What the board does

**Headline** is adult in-person attendance for services that have reported,
against the same number of services in the prior season. Same point, not same
clock time, because Christmas Eve lands on a different weekday each year and
the service times do not line up.

**Campuses reported** is the honest part. Adult worship is entered by hand per
campus per service, so a campus with no row has not reported, which is not the
same as nobody coming. Those campuses render as "Not reported" and are named in
the masthead. They are never shown as a zero.

**Every service** shows all 16, each as Final, Kids checking in, or To come. A
service in progress shows its kids check-in count, which is genuinely live,
because the adult count does not exist until someone enters it.

**Room right now** is worship centre seats only, against
`WorshipSoftCap`. Kids room capacity is deliberately absent: Christmas kids
programming does not use the normal room structure. Hairlines mark 80 percent
and full. A campus with no cap reads "No capacity set", never zero.

**Kids** counts children only. Volunteers are a separate measure and are not
in it. The view this replaces counted both, which is where the old dashboard's
roughly 40 percent inflation came from.

## Known behaviour

The live service is identified as the first expected service with kids checking
in but no adult count yet. Before the first service of the night that produces
a check-in, the board shows the most recent completed service and the pill
reads "Latest" rather than "Live".

Online attendance is carried in the feed as `AdultOnline` but is not on this
board. It has never been in the published Christmas figure. It is on the
year-over-year board as its own series.
