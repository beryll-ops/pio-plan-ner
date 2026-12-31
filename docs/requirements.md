# Requirements for v1.0.0 (draft)

## 1. Scope of v1.0.0

Users: 2 people.

## Features

### F-01 Calendar: day view with day zones

The main screen. Shows one day as a timeline with the person's day zones as
background layers and events on top.

Done when:
- zones render as the background of the timeline: Work, Commute,
  Sleep, Rest, Free, Service
- leftover time between zones shows as the Free (gray) zone
- events appear on top of zones and do not hide the zone layer
- Person A / Mutual / Person B tabs switch the shown data

### F-02 Calendar: week view with day zones

Done when:
- 7 columns, each with zones as background
- week starts on Monday, 24-hour clock

### F-03 Events: create, edit, delete

Event contents (v1): title, date, start hour, end hour, category with color.

Done when:
- an event cannot end before it starts (blocked in UI and enforced in DB)
- delete asks for confirmation

### F-04 Day zones: per-person editor

Done when:
- separate editor view, one template per person
- commutes fill in automatically from a provided duration
- editing one day can override the weekly template for that day only

### F-05 Service time summary

Done when:
- registering time spent in service: simple form (date filled in automatically by a timestamp of entry, duration or start/end)
- weekly goal selectable: 30 h or 50 h
- summary shows hours done this week vs goal and this month vs goal

### F-06 Accounts and login

Done when:
- e-mail + password login (Supabase Auth)
- sign-up is closed: no self-registration; accounts created by the admin
- each person sees only their own private data and the mutual data

### F-07 PWA installation

Done when:
- installable on Android, iOS, Windows, Linux
- app shell opens without network (read-only, see NFR-03)

### F-08 Privacy protection

Done when:
- all traffic over HTTPS
- access control enforced server-side by Row Level Security (see section 4)
- data at rest encrypted by the platform (Supabase/PostgreSQL default)

## 2. Rules with numbers

| ID | Rule |
| --- | --- |
| R-01 | Week starts on Monday. Time format is 24-hour. |
| R-02 | Day zone set: Work, Commute, Sleep, Rest, Free, Ministry. Zones may not overlap within one person's day. |
| R-03 | Zone template covers 24 h per day; the remainder is Free (gray). |
| R-04 | Commute zone duration comes from a user-provided number of minutes: **[TODO: default?]**. |
| R-05 | Service goal is 30 h or 50 h per week, chosen per person. |
| R-06 | Event must satisfy: end > start. Multi-day and all-day events are **not** in v1. |
| R-07 | Quiet hours: Not relevant until notifications return in a later version. |

## 3. Time rules

- All timestamps stored as UTC instants (`timestamptz`); displayed in the
  user's local time zone. Per-user time zone stored in the profile.
- Zone templates are defined in local wall-clock time, not as UTC instants.
- On clock-change days, a local time that does not exist or occurs twice is
  handled as: **[Assumption: skip forward / mark ambiguous — decide in the
  time-design ADR in D7]**.
- v1 does not support recurring events. Recurring events and editing one
  occurrence vs the whole series are deferred (section 6).

## 4. Sharing rules (who can see and change what)

From a perspective of user A data

| Data | Person A | Person B |
| --- | --- | --- |
| Own events | see + change | see only |
| Own day zones | see + change | see only |
| Own service time | see + change | cannot see |
| Mutual events | see + change | see + change |
| PRIVATE event | see + change | cannot see details |

Enforced by RLS policies, one per table per operation (select, insert,
update, delete). UI checks are convenience only.

## 5. Non-functional requirements

| ID | Requirement |
| --- | --- |
| NFR-01 | Devices: current Android Chrome, iOS Safari 16.4+, current Windows and Linux browsers. |
| NFR-02 | Offline: read-only. Cached app shell and last loaded data are viewable; no editing while offline. |
| NFR-03 | Monthly cost: 0 (free tiers only). |
| NFR-04 | Privacy: data on own Supabase project, EU region (Ireland at best) no third-party analytics; no data leaves the project except push infrastructure (deferred with notifications). |
| NFR-05 | Login: e-mail + password only in v1. |
| NFR-06 | Accessibility: color is never the only signal (zones get labels/patterns); touch targets >= 44 px. |
| NFR-07 | Language: Polish UI. i18n-ready code structure (plain string table), translation itself deferred. |

## 6. Edge cases (one shared list)

- No data yet (fresh install): every screen shows an empty state.
- No network: read-onlyd6t6tfrf notice; data from cache; no write attempts.
- Event spanning midnight (end hour < start hour entered): rejected with a
  clear message (R-06).
- Two devices editing the same event: last write wins, **[No conflict UI in v1]**.
- Clock-change days: see section 3.
- Service time entered for the future: reject.

## 7. Deferred from the vision (removed from v1.0.0, with reasons)

| Item | Was | Moved to | Reason |
| --- | --- | --- | --- |
| Offline CRUD + git-style conflict resolution dialog | Must | Should / Won't now | Conflict resolution with editing during merge is a project-sized feature by itself. Read-only offline (NFR-02) covers "check the schedule with no network". |
| Notifications while the app is closed | Must | Should | Needs Web Push, VAPID, Supabase Cron + Edge Function, iOS 16.4+ install flow. Highest-risk item for a solo beginner; the app is usable without it. |
| Passkey + biometrics login | Must | Should | Three auth methods triple the auth surface. E-mail + password is enough for 2 accounts. Biometrics is effectively a passkey anyway. |
| Service-time charts (day and month resolution) | Must | Should | Charts need a rendering choice and extra UI. A weekly total vs goal delivers the Must value. |
| Live service-time timer | Must | Could | Manual entry gives the same data. |
| Month view | Must | Should | Day view with zones is the hardest screen already; three views triple the layout work. Week view covers planning. |
| Server-side encryption beyond platform defaults | Must | covered by NFR-04 | Clarified: platform encryption at rest + HTTPS + RLS. True client-side/end-to-end encryption would break RLS, offline caching and server queries, and is listed under Won't now. |
