# 🔍 Complete Audit System Guide
## How the System Catches, Controls, and Cross-Checks Everything

This guide explains the full audit process — from the rules that govern every gym, to how the system catches everyday errors before they become problems. Think of this as your complete reference for understanding how we keep every event calendar accurate, complete, and trustworthy.

---

## 📋 Table of Contents

1. [The Three Layers of Rules](#the-three-layers-of-rules)
   - [Universal Rules](#-universal-rules-apply-to-every-gym)
   - [Program Rules](#-program-rules-what-counts-as-what)
   - [Gym Rules](#-gym-rules-individual-gym-monitoring)
2. [The Complete Audit Pipeline](#the-complete-audit-pipeline)
3. [How the System Catches Every Change](#how-the-system-catches-every-change)
4. [The 5 Cross-Checking Layers](#the-5-cross-checking-layers)
5. [Everyday Errors the System Catches](#everyday-errors-the-system-catches)
6. [How We Control the System](#how-we-control-the-system)
7. [The Audit History Log](#the-audit-history-log)
8. [How to Read the Stats Dashboard](#how-to-read-the-stats-dashboard)

---

## The Three Layers of Rules

The system uses **three types of rules** that work together like a safety net. Every event that comes in must pass through all three layers.

---

### 🌐 Universal Rules (Apply to EVERY Gym)

**What they are:** Universal rules are the baseline requirements that every single gym must meet, every single month. They live in the database so they can be updated in one place and they apply everywhere instantly.

**Current Universal Rules (Monthly Requirements):**

| Event Type | Required Per Month | What It Means |
|------------|-------------------|---------------|
| **CLINIC** | 1 | Every gym needs at least 1 skills clinic per month |
| **KIDS NIGHT OUT** | 2 | Every gym needs at least 2 KNO events per month |
| **OPEN GYM** | 1 | Every gym needs at least 1 open gym per month |
| **Total Minimum** | **4** | Every gym should have at least 4 tracked events per month |

**How the system enforces universal rules:**
- The requirements are stored in the `monthly_requirements` table in Supabase
- Every time you open the dashboard, the system fetches the current requirements live — there are no hardcoded numbers anywhere in the app
- If requirements change (e.g., KNO goes from 2 to 3 per month), you update one database row and **all gyms immediately reflect the new requirement**
- The stats table at the top of the dashboard shows current vs. required counts for every gym at a glance

**Where you see universal rules in action:**
- The "Monthly Requirements" row at the top of the stats table: `1 Clinic • 2 KNO • 1 Open Gym`
- The "Missing" column — it shows exactly what each gym still needs to reach the universal minimum
- Color-coded cells: faded/transparent = deficient (below required), solid color = meeting the requirement

---

### 🏷️ Program Rules (What Counts as What)

**What they are:** Program rules define how events are classified into categories. This is critical because the wrong category means an event won't count toward the right requirement. The system uses **automatic detection logic** to classify events correctly, and the `event_types` table controls which categories are tracked.

**The Three Tracked Event Types:**

| Type | Display Name | Color Code | Tracked | Minimum Required |
|------|-------------|-----------|---------|-----------------|
| **KIDS NIGHT OUT** | KNO | Purple (#8B5CF6) | ✅ Yes | 2/month |
| **CLINIC** | CLINIC | Blue (#3B82F6) | ✅ Yes | 1/month |
| **OPEN GYM** | OPEN GYM | Green (#10B981) | ✅ Yes | 1/month |

**Other Event Types (Not Tracked Against Monthly Minimums):**

| Type | Color | Why Not Tracked |
|------|-------|----------------|
| CAMP | Yellow (#fde685) | Separate scheduling system |
| SUMMER CAMP | Ice Blue | Seasonal, separate tracking |
| BIRTHDAY PARTY | Light Pink | Not a recurring requirement |
| SPECIAL EVENT | Light Red | Ad hoc, not monthly requirement |
| WORKSHOP | Light Indigo | Not a monthly requirement |

**How Auto-Detection Works (Program Rules in Code):**

When you import events, the system reads the event name and campTypeName from the iClassPro API and applies these rules in order:

```
Step 1: Check if name contains "KIDS NIGHT OUT" or "KNO"
         → Classify as KIDS NIGHT OUT

Step 2: Check if name contains "CLINIC"
         → Classify as CLINIC

Step 3: Check if name contains "OPEN GYM"
         → Classify as OPEN GYM

Step 4: Check if name contains "CAMP" or "SCHOOL YEAR"
         → Classify as CAMP (not tracked)

Step 5: If nothing matches → Default to OPEN GYM
```

**Why this matters:** If an event is tagged wrong, it disappears from the count that matters. For example, a Kids Night Out accidentally classified as an OPEN GYM would reduce the KNO count and inflate the OPEN GYM count — the system would then falsely flag the gym as missing a KNO. The auto-detection prevents this at the source.

**The `is_tracked` flag:** In the `event_types` database table, each event type has an `is_tracked` column. Only types where `is_tracked = true` appear in the stats compliance table. This means you can add new event types (like BIRTHDAY PARTY) without them polluting the compliance metrics.

---

### 🏟️ Gym Rules (Individual Gym Monitoring)

**What they are:** Gym rules apply the universal requirements to each gym individually. Every one of the 10 gyms is tracked separately. A gym that meets requirements doesn't mask a gym that doesn't.

**The 10 Gyms Being Tracked:**

| Code | Full Name | State |
|------|-----------|-------|
| CCP | Capital Gymnastics Cedar Park | TX |
| CPF | Capital Gymnastics Pflugerville | TX |
| CRR | Capital Gymnastics Round Rock | TX |
| EST | Estrella Gymnastics | AZ |
| HGA | Houston Gymnastics Academy | TX |
| OAS | Oasis Gymnastics | AZ |
| RBA | Rowland Ballard Atascocita | TX |
| RBK | Rowland Ballard Kingwood | TX |
| SGT | Scottsdale Gymnastics | AZ |
| TIG | Tigar Gymnastics | CA |

**How per-gym tracking works:**
1. The system filters all events to the **current month only** (not past months, not future months — what's happening right now)
2. For each gym, it counts how many events of each tracked type exist in the current month
3. It compares that count against the universal requirement
4. The deficit (required − current) is shown in the "Missing" column
5. If a gym has 0 KNOs in the current month, the Missing column shows `+2 KNO`; if they have 1, it shows `+1 KNO`

**Gym-level cross-checking:**
- Each gym row in the stats table is independent — a problem at one gym is immediately visible without affecting other gyms
- Clicking any count in the stats table opens the gym's booking page directly, so you can verify the event count against the live iClassPro system
- The "Jump to gym" button in the stats table scrolls the calendar to that gym's section for a visual spot-check

---

## The Complete Audit Pipeline

Here is the exact sequence of what happens from the moment you start an import to the moment it's safely in the database and logged:

```
┌─────────────────────────────────────────────────────┐
│  STEP 1: DATA COMES IN                              │
│  (Paste iClassPro JSON → Convert button)            │
│  • Reads API JSON from iClassPro portal             │
│  • Parses event name, date, time, gym slug, price   │
│  • Detects event type using Program Rules           │
│  • Builds registration URL automatically            │
│  • Detects if any events already exist in database  │
└──────────────────────┬──────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────┐
│  STEP 2: PRE-IMPORT VALIDATION                      │
│  (Happens before anything touches the database)     │
│  • Scan for duplicates WITHIN the new batch         │
│  • Check for missing required fields                │
│    (gym_id, title, date, time, type, event_url)     │
│  • Check all dates are valid (real calendar dates)  │
│  • If real problems found → prompt admin to confirm │
│    or cancel before proceeding                      │
└──────────────────────┬──────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────┐
│  STEP 3: CROSS-CHECK AGAINST DATABASE               │
│  (Compare new batch vs. what's already saved)       │
│  • For each new event, search by URL (primary key)  │
│  • Also search by composite key:                    │
│    gym_id + date + time + type                      │
│  • Result 1: Event is BRAND NEW → add to import     │
│  • Result 2: Event EXISTS but CHANGED → log update  │
│  • Result 3: Event EXISTS, NO CHANGE → skip         │
└──────────────────────┬──────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────┐
│  STEP 4: SHOW IMPORT SUMMARY                        │
│  (Admin sees exactly what will happen)              │
│  ✅ New events to add: X                            │
│  🔄 Events to update: X                             │
│  ⏭️ Unchanged events skipped: X                     │
│  (Which fields changed for updated events)          │
└──────────────────────┬──────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────┐
│  STEP 5: PROCESS AND WRITE TO DATABASE              │
│  New events:                                        │
│  • Consolidate multi-day camps into single records  │
│  • Parse camp date ranges from titles               │
│  • Final field validation (api.js bulkImport)       │
│  • Insert into Supabase 'events' table              │
│                                                     │
│  Changed events:                                    │
│  • Update the existing record in place              │
│  • Preserve the event ID (no orphaned records)      │
└──────────────────────┬──────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────┐
│  STEP 6: AUDIT LOG — EVERY ACTION RECORDED          │
│  For each new event → CREATE log entry              │
│  For each changed field → UPDATE log entry          │
│    (stores old value AND new value)                 │
│  For each deleted event → DELETE log entry          │
│  Manually added event → CREATE log entry            │
│  All entries: timestamp, gym, event, who changed it │
└──────────────────────┬──────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────┐
│  STEP 7: CALENDAR AND STATS REFRESH                 │
│  • Dashboard re-fetches all events from database    │
│  • Stats table recalculates counts for current month│
│  • Missing events column updates instantly          │
│  • Universal rule compliance is immediately visible │
└─────────────────────────────────────────────────────┘
```

---

## How the System Catches Every Change

The system tracks four specific fields for every event update. When any of these change between imports, it's automatically detected and logged:

### Price Changes
- **What's checked:** `existingEvent.price` vs `newEvent.price`
- **Catches:** "Not listed" → actual price, price increases, price decreases
- **Log shows:** old value → new value (e.g., `null → 25`, or `20 → 25`)

### Time Changes
- **What's checked:** `existingEvent.time` vs `newEvent.time`
- **Catches:** Time slot changes, start time changes, end time changes
- **Log shows:** old time → new time (e.g., `6:30 PM - 9:30 PM → 7:00 PM - 10:00 PM`)

### Date Changes
- **What's checked:** `existingEvent.date` vs `newEvent.date`
- **Catches:** Event rescheduled to a different day
- **Log shows:** old date → new date (e.g., `2025-10-10 → 2025-10-17`)

### Title Changes
- **What's checked:** `existingEvent.title` vs `newEvent.title`
- **Catches:** Event renamed, typo corrections, theme changes
- **Log shows:** old title → new title

**Important:** The system catches **every changed field independently.** If a single event has both a price change and a time change, **two separate audit log entries** are created — one for price, one for time. Nothing gets bundled together and hidden.

---

## The 5 Cross-Checking Layers

The system has **five separate checkpoints** that catch different types of errors. Think of them as five independent safety nets, one after another:

### Layer 1: Within-Batch Duplicate Check
**What it catches:** When you accidentally paste the same event twice in the same import.

**How it works:** Before touching the database, the system creates a "fingerprint" for every event in the batch:
```
fingerprint = gym_id + "-" + date + "-" + time + "-" + type
```
If two events have the same fingerprint, only the first one proceeds. The duplicate is silently removed and counted in the summary.

**Example everyday error caught:** You copy-paste a JSON block twice, resulting in 20 events instead of 10. The system deduplicates and only imports 10 unique events.

---

### Layer 2: Database Existence Check (URL Comparison)
**What it catches:** Events that were already imported in a previous session.

**How it works:** Every event has a unique iClassPro URL (e.g., `https://portal.iclasspro.com/capgymroundrock/camp-details/12345`). The system strips any query parameters (the `?` part) and compares the clean URL against every URL already in the database.

**Why URL stripping matters:** iClassPro sometimes adds tracking parameters like `?source=email` to URLs. Without stripping these, `https://portal.iclasspro.com/.../12345?source=email` and `https://portal.iclasspro.com/.../12345` would look like two different events when they're actually the same one.

**Example everyday error caught:** Admin imports October events, then imports them again a week later to catch any new additions. The system recognizes all 12 already-imported events and skips them, only adding any new ones that weren't there before.

---

### Layer 3: Database Existence Check (Composite Key)
**What it catches:** Events where the URL changed but the event is still the same.

**How it works:** If an event doesn't match by URL, the system tries a second match:
```
composite key = gym_id + "-" + date + "-" + time + "-" + type
```
This catches the case where the iClassPro event ID changed (and therefore the URL changed) but the event details are identical — it's still the same event.

**Example everyday error caught:** iClassPro rebuilds their event database over summer and all camp IDs change. Without this layer, every existing event would look "new" and get imported again as a duplicate. The composite key catches them.

---

### Layer 4: Required Field Validation
**What it catches:** Incomplete or malformed event data before it reaches the database.

**Every event must have all six of these fields:**
1. `gym_id` — Which gym owns this event
2. `title` — The event name
3. `date` — When the event occurs (must be a real calendar date)
4. `time` — Start and end time
5. `type` — Event category (CLINIC, KIDS NIGHT OUT, OPEN GYM, CAMP, etc.)
6. `event_url` — The registration/booking link

**What happens if a field is missing:** The import is paused and the admin sees a specific error message like: `Event 3 missing required fields (gym_id, title, date, type, event_url)`. The error includes the event's position in the list so you know exactly which event to fix.

**Date format validation:** The system runs every date through JavaScript's `new Date()` parser. If the date is invalid (e.g., `2025-02-30` — February 30th doesn't exist), it's flagged immediately with the event number and the bad date value.

**Example everyday error caught:** AI-organized data has an event where the gym_id column is blank because the AI couldn't determine which gym it belongs to. The import stops and tells you exactly which event needs a gym assigned.

---

### Layer 5: Monthly Compliance Check (Stats Dashboard)
**What it catches:** Gyms that are below the monthly minimum after all imports are complete.

**How it works:** After every import (and every time you open the dashboard), the stats table recalculates:
- Count of each tracked event type per gym for the **current calendar month only**
- Compare each count against the universal minimum requirement
- Show the deficit clearly in the "Missing" column
- Color-code the count cells (faded = deficient, solid = meeting requirement)

**Example everyday error caught:** After importing a batch of events, the stats table shows SGT (Scottsdale Gymnastics) with `+1 CLINIC` in the Missing column. This means the import was successful but Scottsdale still needs one more clinic for the month — an action item that would be easy to miss without this visual check.

---

## Everyday Errors the System Catches

Here is a plain-language list of the most common mistakes that happen in real event management, and exactly which layer catches each one:

| Error | How It Happens | Which Layer Catches It |
|-------|---------------|----------------------|
| **Same event imported twice** | Admin re-imports a full month's events to catch new ones | Layer 1 (within-batch) + Layer 2 (URL check) |
| **Wrong gym assigned to event** | Copy-paste error puts a Round Rock event under Cedar Park | Layer 4 (field validation) or visible in stats table per gym |
| **Event date is a typo** | `2025-14-05` (month 14 doesn't exist) | Layer 4 (date format check) |
| **Missing registration link** | Event URL field left blank | Layer 4 (required field check) |
| **Price quietly changed** | iClassPro updates an event price | Layer 3 (change detection) → UPDATE audit log |
| **Event rescheduled** | Gym moves KNO from Oct 3 to Oct 10 | Layer 3 (change detection) → UPDATE audit log |
| **Gym under monthly minimum** | A gym only has 1 KNO when 2 are required | Layer 5 (stats dashboard compliance check) |
| **Event classified wrong type** | A CLINIC accidentally tagged as OPEN GYM | Program Rules (auto-detection) prevents it at import |
| **Duplicate in same paste** | Admin accidentally pastes same JSON twice | Layer 1 (within-batch deduplication) |
| **iClassPro IDs changed** | Platform refresh changes all event IDs/URLs | Layer 3 (composite key backup check) |
| **Event added manually then imported** | Same event entered by hand and then bulk imported | Layer 2+3 (URL + composite key) detect it as existing |
| **Deleted event re-imported** | Someone deletes an event, then re-runs the import | System detects it as new and imports — deletion is preserved in audit log |
| **Camp date range wrong** | Camp shows single date instead of multi-day range | Camp consolidation logic rebuilds start_date + end_date |
| **Unknown gym slug from API** | iClassPro URL has an unrecognized gym code | URL built with `UNKNOWN` so it's visible and fixable |

---

## How We Control the System

### Database-Driven Everything
The system has **no hardcoded business rules in the code.** All rules live in Supabase tables:

- **`monthly_requirements` table** → Change the minimum KNO from 2 to 3: update one row, takes effect everywhere instantly
- **`event_types` table** → Add a new event type or change which types are tracked: update one row, no code changes needed
- **`gyms` table** → Add a new gym location: insert one row, it appears on the calendar immediately
- **`gym_links` table** → Update a registration URL: update one row, all links update everywhere

### Admin-Only Actions
These operations are restricted to the admin interface and require deliberate steps:

1. **Bulk Import** — Requires pasting JSON, reviewing the summary, and clicking Import
2. **Manual Add Event** — Opens a modal, requires filling all fields before saving
3. **Delete Event** — Requires confirmation dialog (`"Are you sure?"`)
4. **Edit Event** — Opens edit modal with current values pre-filled

### Confirmation Gates
Before any destructive or large action, the system asks for confirmation:
- **Delete:** `"Are you sure you want to delete [event name]? This action cannot be undone."`
- **Import with problems:** `"IMPORT VALIDATION ISSUES DETECTED: [specific issue]. Do you want to continue anyway?"`

### Audit Log as the Ultimate Control
Every action is permanently recorded in the `event_audit_log` table. This means:
- Nothing can be silently changed — every modification leaves a trail
- If a mistake is made, you can see exactly what changed, when, and what the old value was
- The audit log cannot be altered through the normal interface — it is append-only

---

## The Audit History Log

### How to Access
1. **Ctrl+Click** (or **Cmd+Click on Mac**) on the date/time displayed below the main title
2. The audit history modal opens showing the last 100 changes

### What Each Log Entry Contains

| Field | Description | Example |
|-------|-------------|---------|
| **Timestamp** | Exact date and time of the change | `Sep 17, 2025, 3:26 PM` |
| **Action** | Type of change | `CREATE`, `UPDATE`, or `DELETE` |
| **Event Title** | Name of the event that was changed | `Kids Night Out \| Ages 4-13 \| October 3, 2025` |
| **Gym** | Which gym owns the event | `CCP` |
| **Event Date** | When the event occurs | `2025-10-03` |
| **Field Changed** | Which specific field changed (UPDATE only) | `price`, `time`, `date`, or `title` |
| **Old Value** | What it was before (UPDATE/DELETE) | `20` or the full event title |
| **New Value** | What it is now (CREATE/UPDATE) | `25` or the full event data |
| **Changed By** | Who made the change | `Bulk Import` or `Manual Add` |

### Reading the Color Codes
- 🟢 **Green badge** = CREATE (new event added)
- 🔵 **Blue badge** = UPDATE (existing event changed)
- 🔴 **Red badge** = DELETE (event removed)

### What the Log Tells You
- **For CREATE entries:** The `new_value` column contains the full event description including title and date
- **For UPDATE entries:** Both `old_value` and `new_value` are shown, with old crossed out in red and new shown in green — exactly like a "track changes" view
- **For DELETE entries:** The event title is preserved in `old_value` so you can see what was removed even after it's gone from the calendar

### Database Table Structure
```sql
event_audit_log (
  id           -- Auto-incrementing record number
  event_id     -- Links to the event in the events table
  gym_id       -- Which gym (e.g., 'CCP', 'TIG')
  action       -- 'CREATE', 'UPDATE', or 'DELETE'
  field_changed -- Which field changed (or 'all' for creates/deletes)
  old_value    -- Value before the change
  new_value    -- Value after the change
  changed_by   -- 'Bulk Import' or 'Manual Add'
  changed_at   -- Exact timestamp (stored as UTC)
  event_title  -- Preserved copy of event name
  event_date   -- Preserved copy of event date
)
```

---

## How to Read the Stats Dashboard

The Special Event Statistics by Gym table at the top of the dashboard is the main compliance view. Here's how to read it:

### Column Meanings

| Column | What It Shows |
|--------|---------------|
| **Gym** | Gym code (click to jump to that gym in the calendar) |
| **CLINIC** | Count of CLINIC events this month / required (1) |
| **KNO** | Count of KIDS NIGHT OUT events this month / required (2) |
| **OPEN GYM** | Count of OPEN GYM events this month / required (1) |
| **Total Tracked** | Sum of all three tracked types combined (minimum: 4) |
| **Missing** | Exactly what the gym still needs to meet requirements |
| **CAMPS** | Count of camp events (tracked separately, no monthly minimum) |

### Color System in the Count Cells
- **Full color / solid background** = Meets or exceeds the requirement for that type ✅
- **Faded / transparent background** = Below the required count ⚠️
- **Red text in Total column** = Overall total is below the monthly minimum ❌
- **Green text in Total column** = Meeting or exceeding overall minimum ✅

### The Missing Column Format
The Missing column shows what each gym still needs in plain language:
- `+2 KNO` = Needs 2 more Kids Night Out events
- `+1 CLINIC` = Needs 1 more clinic
- `+1 KNO +1 CLINIC` = Needs both
- *(blank)* = Gym is fully compliant for the month ✅

### Clicking the Count Numbers
Every count number in the stats table is a clickable link. Clicking it opens the gym's corresponding booking/registration page in a new tab. This lets you **instantly cross-check** the number you see in the dashboard against what the gym is actually advertising on their website.

---

## Quick Reference: Complete Validation Flow

```
New Event Data
     │
     ▼
[1] JSON Parse & Type Detection ──────────────────── Catches: Malformed JSON, wrong event type
     │
     ▼
[2] Within-Batch Deduplication ───────────────────── Catches: Same event pasted twice
     │
     ▼
[3] Required Fields Check ────────────────────────── Catches: Missing gym, date, URL, title, time, type
     │
     ▼
[4] Date Format Validation ───────────────────────── Catches: Impossible dates, bad date strings
     │
     ▼
[5] URL-Based Database Lookup ────────────────────── Catches: Already-imported events
     │
     ▼
[6] Composite Key Database Lookup ────────────────── Catches: Same event with new URL/ID
     │
     ├──► Already Exists + Same → SKIP (logged in summary)
     ├──► Already Exists + Changed → UPDATE + AUDIT LOG
     └──► Brand New → INSERT + AUDIT LOG
                                │
                                ▼
                        [7] Stats Recalculation ──── Catches: Gyms still below monthly minimum
```

This system ensures that no event is missed, no duplicate slips through, no silent change goes unlogged, and every gym stays accountable to the same monthly standards — all automatically, every time you run an import. 🎯
