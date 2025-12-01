# Features Overview

Workflowy Calendar Sync offers a comprehensive set of features designed to seamlessly integrate your Workflowy task management with your calendar system.

---

## Core Features

### 🔄 Calendar Sync

Automatically sync your Workflowy items to Google Calendar. Items with dates and specific tags are identified and created as calendar events.

**How it works:**
1. Add dates to your Workflowy items using Workflowy's native date picker
2. Optionally add a tag to route the item to a specific calendar (e.g., `#cal-work`)
3. The sync engine identifies these items and creates corresponding calendar events
4. Events are deduplicated to prevent duplicates on subsequent syncs

**Sync Directions:**
- ✅ **Workflowy → Calendar** — Fully supported
- 🔄 **Calendar → Workflowy** — Coming soon

---

### 🏷️ Tag-Calendar Mappings

Create flexible mappings between Workflowy tags and target calendars. This allows you to use a single Workflowy account while routing items to multiple calendars.

**Example Mappings:**
| Tag | Target Calendar |
|-----|-----------------|
| `#cal-work` | Work Calendar |
| `#cal-personal` | Personal Calendar |
| `#cal-family` | Family Shared Calendar |
| `#cal-exercise` | Fitness Calendar |

**Features:**
- Unlimited mappings per user
- Enable/disable individual mappings without deleting
- Items without tags go to your default calendar
- OR logic: items matching any mapped tag are synced

---

### ⏰ Scheduled Sync

Set up automatic background syncing so your calendars stay up-to-date without manual intervention.

**Options:**
- Enable/disable automatic sync
- Syncs run at regular intervals
- Manual sync available at any time
- View sync history and status

---

### 📋 Carry Over Unfinished To-Dos

Never lose track of incomplete tasks. This feature automatically moves unfinished to-do items from past days to today.

**How it works:**
1. Scans your calendar tree (Year → Month → Day structure)
2. Identifies incomplete to-do items under past day nodes
3. Moves them to today's day node
4. Keeps your current day's list up-to-date

**Configuration:**
- Enable/disable automatic carryover
- Set a specific time for daily carryover (e.g., midnight)
- Preview what would be moved before executing
- Manual trigger available

**What qualifies for carryover:**
- ✅ Items marked as to-dos (checkbox items)
- ✅ Items under a day node in your calendar structure
- ✅ Items that are incomplete
- ❌ Regular bullets (non-checkbox items)
- ❌ Items outside the calendar tree

---

### 📅 Multiple Calendar Sources

Connect multiple calendar sources to have a unified view and flexible sync options.

**Supported Sources:**

#### Google Calendar
- Full OAuth 2.0 authentication
- Read and write access
- Select which calendars to sync
- Create events from Workflowy items

#### iCal Feeds
- Import from any iCal-compatible calendar
- Read-only import
- Great for subscribing to external calendars

---

### 🔐 User Data Isolation

Your data is secure and isolated. Each user has their own dedicated database for storing:
- Cached Workflowy data
- Tag-calendar mappings
- Sync state and history
- Calendar selections

This architecture ensures:
- Complete data isolation between users
- Fast queries without affecting other users
- Data portability and control

---

## Sync Optimization

### Incremental Updates

After the initial full sync, subsequent syncs only process changed items:

1. **First sync**: Full import of all relevant Workflowy nodes
2. **Following syncs**: Only process items modified since last sync
3. **Cache system**: 15-minute cache reduces API calls

This significantly improves performance for users with large Workflowy databases.

### Deduplication

The system tracks synced events to prevent duplicates:
- Each Workflowy item is linked to its calendar event
- Re-syncing the same item updates (not duplicates) the event
- Deletions from Workflowy can be handled manually

---

## Coming Soon

Features currently in development:

| Feature | Description | ETA |
|---------|-------------|-----|
| **Calendar → Workflowy** | Create Workflowy items from calendar events | Q1 2025 |
| **Conflict Resolution** | Handle conflicting changes between systems | Q1 2025 |
| **Microsoft Outlook** | Full Outlook calendar integration | Q2 2025 |
| **Notifications** | Pushover/email notifications for sync status | Q1 2025 |

---

## Feature Requests

Have an idea for a new feature? We'd love to hear it!

[Submit a Feature Request](../../../issues/new?template=feature_request.md)