# Getting Started

This guide walks you through setting up Workflowy Calendar Sync for the first time.

---

## Prerequisites

Before you begin, you'll need:

1. **A Workflowy Account** — With API access (available on Pro plans)
2. **A Google Account** — For Google Calendar integration
3. **Beta Access** — Currently in private beta (request access on our website)

---

## Step 1: Create Your Account

1. Visit the Workflowy Calendar Sync website
2. Click **"Sign Up"** or use your beta invitation link
3. Enter your email address and create a password
4. Verify your email by clicking the link sent to your inbox

---

## Step 2: Connect Workflowy

Your Workflowy API key allows the app to read your Workflowy data.

### Getting Your Workflowy API Key

1. Log in to [Workflowy](https://workflowy.com)
2. Go to **Settings** → **Integrations** → **API**
3. Generate a new API key
4. Copy the key (it will only be shown once)

### Connecting in the App

1. Go to **Settings** → **Workflowy**
2. Paste your API key
3. Click **Save**
4. The app will verify the connection and show a success message

---

## Step 3: Set Up Your Database

Each user gets their own isolated database for storing sync data. We use [Turso](https://turso.tech) — a fast, SQLite-compatible cloud database.

### Creating a Turso Database (Free)

1. Visit [app.turso.tech/signup](https://app.turso.tech/signup) and create a free account
2. Click **"Create Database"** (top left)
3. Name it something like `workflowy-sync`
4. Select the **default** group
5. Click **Create**

### Getting Your Database Credentials

**Database URL:**
1. Click on your database
2. Copy the hostname (e.g., `your-db-name-yourname.turso.io`)

**Auth Token:**
1. Go to database **Settings** → **Tokens**
2. Click **"Create Token"**
3. Set expiration to **"Never expire"**
4. Copy the generated token

### Connecting in the App

1. Go to **Settings** → **Database**
2. Enter your database hostname (without `libsql://` prefix)
3. Enter your auth token
4. Click **"Connect & Initialize"**
5. Wait for the tables to be created automatically

---

## Step 4: Connect Google Calendar

Link your Google Calendar to enable syncing.

### OAuth Connection

1. Go to **Settings** → **Calendar Sources**
2. Click **"Add Google Calendar"**
3. You'll be redirected to Google's login page
4. Sign in and grant calendar access
5. You'll be redirected back to the app

### Selecting Calendars

After connecting, you'll see a list of your calendars:
1. Enable calendars you want to sync to
2. Select a **default calendar** for untagged items
3. Click **Save**

---

## Step 5: Configure Sync Settings

Set up how items sync between Workflowy and your calendars.

### Setting Up Tag Mappings

Tag mappings route Workflowy items to specific calendars based on hashtags.

1. Go to **Settings** → **Calendar Sync**
2. Click **"Add Tag Mapping"**
3. Enter a tag name (e.g., `cal-work`)
4. Select the target calendar
5. Click **Save**

**Example Setup:**
| Tag | Calendar |
|-----|----------|
| `cal-work` | Work Calendar |
| `cal-personal` | Personal Calendar |

### Setting Your Default Calendar

Items without specific tags go to your default calendar:
1. Go to **Settings** → **Calendar Sync**
2. Select your preferred default calendar
3. Click **Save**

---

## Step 6: Test Your Setup

### Manual Sync Test

1. In Workflowy, create a test item with a date:
   ```
   Test meeting #cal-work
   ```
   (Use Workflowy's date picker to add a date)

2. Go to **Settings** → **Manual Sync**
3. Click **"Sync Now"**
4. Check your Google Calendar — the event should appear

### Verify the Sync

- Open Google Calendar
- Navigate to the date you set
- Look for your test event
- Success! Your sync is working

---

## Step 7: Enable Automatic Sync (Optional)

To keep things synced automatically:

1. Go to **Settings** → **Manual Sync**
2. Enable **"Automatic Sync"**
3. Your calendars will now sync every 15 minutes

---

## Step 8: Configure Carryover (Optional)

Never lose track of unfinished to-dos:

1. Go to **Settings** → **Carry Over**
2. Enable **"Automatic Carryover"**
3. Set your preferred time (e.g., `00:00` for midnight)
4. Click **Save**

This will automatically move incomplete to-dos from past days to today.

---

## You're All Set! 🎉

Your Workflowy Calendar Sync is now configured. Here's a quick recap:

✅ Workflowy connected  
✅ Database configured  
✅ Google Calendar linked  
✅ Tag mappings created  
✅ (Optional) Automatic sync enabled  
✅ (Optional) Carryover configured  

---

## Next Steps

- [Learn about all features](./features.md)
- [View the FAQ](./faq.md)
- [Report a bug or request a feature](../../../issues/new/choose)

---

## Troubleshooting

### "API key invalid" error
- Make sure you copied the entire key
- Generate a new key in Workflowy if needed

### "Database connection failed"
- Verify your hostname is correct (no `libsql://` prefix)
- Check that your token hasn't expired
- Try generating a new token

### "Calendar not syncing"
- Ensure the calendar is enabled in Settings → Calendars
- Check that your tag mapping is active
- Try a manual sync first

### Events appearing on wrong calendar
- Verify your tag spelling matches the mapping
- Check that the correct calendar is selected for the tag
- Ensure items without tags go to your default calendar

Need more help? [Open an issue](../../../issues/new?template=bug_report.md) and we'll help you out.