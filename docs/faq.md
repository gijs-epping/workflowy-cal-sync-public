# Frequently Asked Questions

Find answers to common questions about Workflowy Calendar Sync.

---

## General Questions

### What is Workflowy Calendar Sync?

Workflowy Calendar Sync is a web application that automatically syncs your Workflowy items with external calendars like Google Calendar. It bridges the gap between Workflowy's powerful task management and calendar-based scheduling.

### Is it free?

During the beta period, access is free for all beta users. Pricing for the general release has not been determined yet.

### How do I get access?

Currently, the application is in private beta. You can request access by joining our waitlist on the website.

---

## Workflowy Questions

### Do I need Workflowy Pro?

You need access to Workflowy's API, which requires a Workflowy Pro subscription. The API key is required to read your Workflowy data.

### Will my Workflowy data be modified?

The sync process **only reads** from Workflowy for calendar sync. The only feature that modifies Workflowy data is the **Carry Over** feature, which moves unfinished to-dos from past days to today (and only when enabled).

### What Workflowy structures are supported?

The app supports flexible calendar tree structures:
- `Year → Month → Week → Day`
- `Year → Month → Day`

Items are identified by Workflowy's native `<time>` tags (the dates you add using Workflowy's date picker).

### How often is my Workflowy data cached?

Data is cached for 15 minutes. After initial sync, only modified items are re-fetched, making subsequent syncs very fast.

---

## Calendar Questions

### Which calendars are supported?

Currently supported:
- ✅ **Google Calendar** — Full read/write integration
- ✅ **iCal Feeds** — Read-only import from any iCal URL

Planned for future releases:
- 📋 Microsoft Outlook
- 📋 Apple Calendar

### Can I sync to multiple calendars?

Yes! You can:
1. Connect multiple calendar sources
2. Create tag mappings to route items to specific calendars
3. Set a default calendar for untagged items

### Will deleting an event in Google Calendar delete it in Workflowy?

Currently, no. The sync is primarily one-way (Workflowy → Calendar). Bi-directional sync with deletion handling is planned for future releases.

### How are duplicate events prevented?

Each synced event is tracked with a unique identifier linking it to the original Workflowy item. When you sync again, existing events are updated rather than duplicated.

---

## Sync Questions

### How often does automatic sync run?

When enabled, automatic sync runs every 15 minutes.

### Why isn't my item syncing?

Check the following:
1. **Does the item have a date?** Items need a date (via Workflowy's date picker) to sync
2. **Is the tag mapped?** If using tags, ensure a mapping exists
3. **Is the calendar enabled?** Check Settings → Calendars
4. **Is the mapping active?** Mappings can be disabled

### Can I sync items without tags?

Yes! Items with dates but without tags will sync to your **default calendar**.

### What happens during a sync?

1. The app fetches items from your Workflowy (using cache when possible)
2. Items with dates are identified
3. Items are matched to calendars based on tag mappings
4. Calendar events are created or updated
5. Sync history is recorded

---

## Carry Over Feature

### What is the Carry Over feature?

Carry Over automatically moves incomplete to-do items from past days to today. This ensures you never lose track of unfinished tasks.

### What qualifies for carry over?

Items must be:
- ✅ Marked as to-dos (checkbox items in Workflowy)
- ✅ Located under a day node in your calendar structure
- ✅ Incomplete (not checked off)

Items that don't qualify:
- ❌ Regular bullets (non-checkbox items)
- ❌ Items outside your calendar tree
- ❌ Completed items

### When does carry over run?

You can configure it to run:
- **Manually** — Click the button whenever you want
- **Automatically** — At a specific time each day (e.g., midnight)

### Will it carry over items with dates?

Yes, the carry over feature moves **all incomplete to-dos**, including those with specific dates. This keeps them visible on today's list rather than hidden in the past.

---

## Technical Questions

### Is my data secure?

Yes. Security measures include:
- Each user has an isolated database
- OAuth 2.0 for Google Calendar (we never see your Google password)
- Your Workflowy API key is stored encrypted
- No third-party analytics or tracking

### What is Turso?

[Turso](https://turso.tech) is a SQLite-compatible cloud database. We use it to give each user their own isolated database for storing sync data. Turso offers a generous free tier.

### Why do I need my own database?

Per-user databases ensure:
- Complete data isolation from other users
- Fast queries without affecting others
- You control your own data
- Data portability

### What data is stored?

Your user database stores:
- Cached Workflowy items (only items relevant to sync)
- Tag-calendar mappings you've created
- Calendar selections and preferences
- Sync history and timestamps

We do NOT store:
- Your complete Workflowy content
- Google account credentials
- Personal information beyond your email

---

## Account Questions

### Can I delete my account?

Yes. Contact us to request account deletion. All your data, including your isolated database, will be permanently removed.

### Can I export my data?

Data export functionality is planned for a future release.

### What happens to my data if I disconnect?

If you disconnect Workflowy or Google Calendar:
- Your mappings and settings are preserved
- Sync will stop until you reconnect
- Previously synced events remain on your calendar

---

## Troubleshooting

### "API key invalid" error

- Ensure you copied the entire key
- Generate a fresh key in Workflowy Settings → API
- Keys may be invalidated if your Workflowy subscription lapses

### "Database connection failed"

- Verify your Turso hostname is correct (without `libsql://` prefix)
- Check that your auth token hasn't expired
- Try generating a new token in Turso dashboard

### Events not appearing on calendar

1. Perform a manual sync first
2. Check that the item has a proper date
3. Verify the tag mapping is correct and active
4. Ensure the target calendar is enabled

### Sync taking too long

- First sync is slower (full export)
- Subsequent syncs use incremental updates
- Large Workflowy accounts may take longer initially

---

## Still Have Questions?

Can't find what you're looking for?

- [Open a Discussion](../../../discussions) for general questions
- [Submit a Bug Report](../../../issues/new?template=bug_report.md) for issues
- [Request a Feature](../../../issues/new?template=feature_request.md) for ideas