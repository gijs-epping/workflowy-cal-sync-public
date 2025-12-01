# Workflowy Calendar Sync

> **Bridge your Workflowy tasks with your calendar** — automatically sync tagged items between Workflowy and Google Calendar.

![Status: Beta](https://img.shields.io/badge/Status-Beta-yellow)
![Platform: Web](https://img.shields.io/badge/Platform-Web-blue)

---

## 🎯 What is Workflowy Calendar Sync?

Workflowy Calendar Sync is a web application that bridges the gap between your Workflowy task management and your external calendars. If you use Workflowy's hierarchical structure for planning and want those items to appear on your Google Calendar (or vice versa), this tool automates that process.

### The Problem

Many Workflowy power users organize their tasks in calendar-like structures:
```
2025
  └─ December
       └─ Week 49
            └─ Mon, Dec 1
                 ├─ Team standup meeting #cal-work
                 ├─ Review project proposals
                 └─ Call with client #cal-work
```

But manually duplicating these to Google Calendar is tedious. **Workflowy Calendar Sync solves this**.

---

## ✨ Features

### 🔄 Bi-directional Sync
Sync items from Workflowy to Google Calendar based on tags. Future updates will support syncing calendar events back to Workflowy.

### 🏷️ Tag-Based Routing
Use hashtags to route items to specific calendars:
- `#cal-work` → Work Calendar
- `#cal-personal` → Personal Calendar
- `#cal-project` → Project Calendar

Create unlimited tag-calendar mappings to match your workflow.

### ⏱️ Scheduled Automation
Set it and forget it. Configure automatic syncing at intervals that work for you. Manual sync is always available when needed.

### 📅 Carry Over Unfinished To-Dos
Automatically move incomplete to-do items from past days to today. Never lose track of unfinished tasks hidden in yesterday's list.

### 🌐 Multiple Calendar Sources
- **Google Calendar** — Full OAuth integration with read/write support
- **iCal Feeds** — Import from any calendar that supports iCal URLs

### 🔐 Secure & Private
- Your data stays in your control with per-user isolated databases
- OAuth 2.0 authentication for Google Calendar
- No third-party tracking or analytics

---

## 🚀 How It Works

1. **Connect Workflowy** — Add your Workflowy API key
2. **Link Calendar** — Authenticate with Google Calendar
3. **Create Mappings** — Define which tags sync to which calendars
4. **Let It Sync** — Automatic background syncing keeps everything in sync

### Example Workflow

```
In Workflowy:
─────────────
<time>Mon, Dec 1, 2025</time> Team Meeting #cal-work

↓ Automatic Sync ↓

In Google Calendar (Work):
──────────────────────────
📅 Team Meeting
   Dec 1, 2025
```

---

## 📋 Feature Roadmap

| Feature | Status |
|---------|--------|
| Workflowy → Google Calendar | ✅ Available |
| Google Calendar → Workflowy | 🔄 In Progress |
| iCal Feed Import | ✅ Available |
| Carry Over To-Dos | ✅ Available |
| Microsoft Outlook | 📋 Planned |
| Apple Calendar | 📋 Planned |
| Mobile App | 💭 Considering |

---

## 🙋 Frequently Asked Questions

<details>
<summary><strong>What Workflowy structures are supported?</strong></summary>

The app supports flexible calendar tree structures:
- `Year → Month → Week → Day`
- `Year → Month → Day`

Items are identified by Workflowy's native `<time>` tags.
</details>

<details>
<summary><strong>Can I sync multiple Workflowy accounts?</strong></summary>

Currently, each user account supports one Workflowy connection. Multi-account support may be added in future releases.
</details>

<details>
<summary><strong>How often does automatic sync run?</strong></summary>

Automatic sync runs every 15 minutes when enabled. Manual sync is always available for immediate updates.
</details>

<details>
<summary><strong>Is my data secure?</strong></summary>

Yes. Each user has an isolated database. We use OAuth 2.0 for Google Calendar authentication (we never see your Google password). Workflowy API keys are stored encrypted.
</details>

<details>
<summary><strong>What happens to events when I delete them in Workflowy?</strong></summary>

Currently, deleting an item in Workflowy doesn't automatically delete the corresponding calendar event. Bi-directional sync improvements are planned.
</details>

---

## 🐛 Bug Reports & Feature Requests

Found a bug or have a feature idea? We'd love to hear from you!

- **Bug Reports** → [Open an Issue](../../issues/new?template=bug_report.md)
- **Feature Requests** → [Open an Issue](../../issues/new?template=feature_request.md)
- **Questions** → [Start a Discussion](../../discussions)

---

## 🔒 Beta Access

Workflowy Calendar Sync is currently in **private beta**. 

Interested in early access? [Join the waitlist](#) to be notified when spots open.

---

## 📄 License

This project is proprietary software. Source code is not publicly available.

---

## 💬 Connect

- **Website**: [Coming Soon](#)
- **Twitter**: [Coming Soon](#)
- **Email**: [Coming Soon](#)

---

<p align="center">
  <em>Built for Workflowy enthusiasts who love keeping their calendar in sync.</em>
</p>