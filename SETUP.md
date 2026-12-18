# Christmas Live: setup runbook

Every step, in order. Roughly 45 minutes. Nothing here depends on anything in
the YoY build.

---

## Part 1. GitHub, about 10 minutes

**1.1** Create a new public repo named `christmas-live` under
`andrew-c-george`. Public matters: GitHub Pages will not serve a private repo
on a free account, and Tableau has to fetch the page.

**1.2** Put these in the root:

```
index.html
christmas-live.trex
README.md
tableau.extensions.1.latest.min.js
```

**1.3** `tableau.extensions.1.latest.min.js` is not in what I sent. Copy it
from the root of your `yoy-attendance` repo. The file must sit beside
`index.html`, not in a `lib/` folder, because `index.html` loads it from `./`.

**1.4** Push to `main`.

**1.5** Settings, Pages. Source: **Deploy from a branch**. Branch: `main`,
folder `/ (root)`. Save.

**1.6** Wait for the green tick on the Pages deploy, then open
`https://andrew-c-george.github.io/christmas-live/index.html` in a browser.

You should see, on a warm off-white page, the words **Connecting to the
dashboard.** That is the correct result outside Tableau and it is as far as it
gets there. If you see a blank white page, open the browser console: a 404 on
`tableau.extensions.1.latest.min.js` means step 1.3 did not happen.

---

## Part 2. Tableau Cloud safe list, about 2 minutes

**2.1** Tableau Cloud, Settings, Extensions.

**2.2** Under **Dashboard Extension Safe List**, add:

```
https://andrew-c-george.github.io/christmas-live/index.html
```

**2.3** Full data access: **No**. The extension uses the summary data API only
and the manifest has no `<permissions>` block. If you grant full data access it
will still work, but viewers get a prompt they do not need.

**2.4** User prompts: **No**.

---

## Part 3. The workbook, about 25 minutes

New workbook in Tableau Desktop 2026.2. Save it as **Christmas Attendance Live**.

### 3.1 Data sources, both LIVE

Connect to the Azure SQL server. Add **two separate data sources** in the same
workbook:

| Data source | View |
|---|---|
| Christmas Live Feed | `dbo.Tableau_ChristmasAttendance_LiveFeed` |
| Christmas Schedule | `dbo.Tableau_ChristmasServiceSchedule` |

On each one, top right of the Data Source tab, set the connection to **Live**.
Not Extract. This is the single most important setting in the whole build. The
extension polls every 60 seconds and refreshes the source first, but it can
only ever show what the source has, and an extract on a schedule turns the
board into a stale snapshot with a live badge on it.

Switch both back to Extract after the 26th.

### 3.2 Worksheet `feed_live_service`

New worksheet. Name it exactly `feed_live_service`. Lower case, underscores.
The extension matches on the name and it is case sensitive.

Using **Christmas Live Feed**:

Drag to **Rows**, in this order:

```
SeasonLabel, SeasonYear, ServiceDate, ServiceDayAbbrev,
ServiceTime, IsCentralTime, CampusId, CampusName
```

Set `ServiceDate` to **Exact Date**, discrete (blue). Right-click the pill,
Exact Date, then Discrete.

Drag **Measure Values** to **Text**. In the Measure Values card, keep only
these, and set the aggregation on each:

| Measure | Aggregation |
|---|---|
| AdultInPerson | SUM |
| AdultOnline | SUM |
| KidsCheckedIn | SUM |
| EarlyChildhood | SUM |
| Elementary | SUM |
| KidsVolunteers | SUM |
| ReportedAdult | **MAX** |
| ReportedKids | **MAX** |
| WorshipSoftCap | **MAX** |
| WorshipFirmCap | **MAX** |

To change one: right-click the pill in the Measure Values card, Measure,
Maximum.

The four MAX ones matter. `WorshipSoftCap` summed across services invents
seats, and `ReportedAdult` summed is a count rather than a flag.

No filters on this sheet. The extension does its own filtering and a quick
filter here will only fight it.

### 3.3 Worksheet `feed_live_schedule`

New worksheet named exactly `feed_live_schedule`.

Using **Christmas Schedule**:

Drag to **Rows**:

```
SeasonYear, CategoryGroup, ServiceDate, ServiceDayAbbrev,
ServiceTime, IsCentralTime, ScheduleName
```

`ServiceDate` as Exact Date, discrete, same as above.

Create a calculated field named **Is Current Season**:

```
[SeasonYear] = { FIXED : MAX([SeasonYear]) }
```

Drag it to Filters, tick **True**. This self-maintains, so next December it
picks up 2027 without you touching it.

No measures needed on this sheet.

### 3.4 Dashboard

New dashboard named **Christmas Live**.

Size: **Fixed size**, 1440 x 900.

Drag an **Extension** object onto it. In the dialog choose **Access Local
Extensions** and select `christmas-live.trex` from wherever you cloned the
repo. Allow it when prompted.

Set the extension zone to **Floating**, then in Layout set:

```
x: 0    y: 0    w: 1440    h: 900
```

Now drag `feed_live_service` onto the dashboard. Set it to **Floating**, then
in Layout:

```
x: -571429    y: 0    w: 400    h: 300
```

Same for `feed_live_schedule`:

```
x: -571429    y: 400    w: 400    h: 300
```

They are off canvas, so you will not see them, but the extension can read them.
If you lose track of one, the Layout pane's item hierarchy on the left lists
every object on the dashboard.

Turn off the title on both feed sheets. Right-click each in the item
hierarchy, untick Show Title.

At this point the extension should render. If it says *"Add worksheets named
feed_live_service and feed_live_schedule"*, the names do not match exactly.

### 3.5 Phone layout

In the Dashboard pane, under Device Preview, add a **Phone** layout.

Tableau will auto-generate it. Delete whatever it generates, then add the
extension zone and both feed sheets to the phone layout as well.

Set the phone extension zone to Floating:

```
x: 0    y: 0    w: 375    h: 1500
```

The page is fluid and reflows below 860px and again below 560px: the 16 service
cards go from 8 across to 4 to 2, the campus table and the capacity panel stack,
and the big number stays above the fold. The tall zone is so the Tableau mobile
app gives it room to scroll rather than squashing it.

---

## Part 4. Publish, about 5 minutes

**4.1** Server, Publish Workbook. Project: **Attendance/Capacity**.

**4.2** Name: **Christmas Attendance Live**.

**4.3** Under Data Sources, Edit: set both connections to **Embedded
password**. If they prompt per-viewer, the extension gets no data and the board
sits empty for everyone but you.

**4.4** Tick **Show sheets as tabs** off. Nobody needs to see the feed
worksheets.

**4.5** Publish.

---

## Part 5. Verify, about 5 minutes

Open the published dashboard in a browser, not in Desktop.

**5.1** The masthead should read a date and **0 of 13 campuses reported**, with
a line naming all 13 as not yet reported. That is correct today. The services
have not happened.

**5.2** The service strip should show **16 cards**, every one reading **To
come**, in order: 6 on Wednesday the 23rd starting 5:00 PM, then 10 on Thursday
the 24th starting 11:00 AM and ending 11:00 PM. Two of them carry **CT**.

If you see fewer than 16, the schedule feed is filtered wrong. If you see 31,
`Is Current Season` is not applied and it is showing kids schedules too, which
means the `CategoryGroup = 'Adult'` filter inside the extension found nothing to
narrow.

**5.3** The campus table should list every campus as **Not reported**, with
last year's figures in the middle column. No zeros anywhere.

**5.4** Capacity should read **No services have started yet.**

**5.5** Open it in the Tableau mobile app on your phone. Check that the big
number and the campuses-reported line are both visible without scrolling.

**5.6** Leave it open on a desktop for three minutes and confirm the **Updated**
time in the masthead moves. That proves the 60 second poll is running.

---

## On the night

The first thing that will move is kids check-in, because that is real time. The
big number will not move until someone at a campus enters an adult count, and
that is the gap the campuses-reported line exists to make visible.

If a campus total looks impossible, the raw service name is in
`Tableau_ChristmasAttendance.ServiceName` and the row will tell you which of the
four naming conventions it came from.
