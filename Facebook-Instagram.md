# Facebook & Instagram

---

## Account Requirements

> ⚠️ **A personal Facebook profile will not work.**

You need:
- A **Facebook Page** set up at [business.facebook.com](https://business.facebook.com)
- Page linked to a **Business Manager** or configured as a **Professional Creator Page**
- **Admin or Editor** role on the Page

For Instagram automation: your Instagram must be connected to your Facebook Page as a **Professional (Creator or Business)** account.

---

## Setup (First Time)

```
connect my facebook page
```

OpenClaw registers you and sends a one-time browser link. Open it, log in with Facebook (~30 seconds), close the tab. All Facebook and Instagram commands are now active.

### Accept Terms of Service
Before the bot can post live replies you must accept the SocialConductor ToS:

**https://podium.socialconductor.ai/terms**

Takes 30 seconds. Until accepted, the bot runs in **simulation mode** — replies are generated but not posted. You'll see a `terms_required` error as a reminder.

### Trial
New accounts get a **7-day free trial** with up to **30 AI replies per day**.
After the trial: [podium.socialconductor.ai/upgrade](https://podium.socialconductor.ai/upgrade)

---

## Bot Control

| Command | What happens |
|---------|-------------|
| `check my facebook bot` | Mode, plan, trial status, daily usage, last 3 replies |
| `pause my facebook bot` | Hold ON — AI replies stop immediately |
| `resume my facebook bot` | Hold OFF — AI replies resume |
| `enable facebook bot` | Turns on auto-reply |
| `disable facebook bot` | Turns off auto-reply |
| `facebook simulation mode on` | Replies generated but not posted |
| `facebook simulation mode off` | Bot posts for real |
| `show my facebook pages` | All connected pages with status and plan |

---

## Comment Logs

| Command | What happens |
|---------|-------------|
| `show recent facebook comments` | Last 5 log entries |
| `show posted facebook comments` | Only successfully posted replies |
| `show facebook skipped comments` | Comments filtered by gates |
| `show my facebook leads` | Lead-flagged comments (price, buy, how much…) |
| `show comment detail for [id] on facebook` | Full context, vibe, gate details for a comment |

---

## Replies

| Command | What happens |
|---------|-------------|
| `reply to facebook comment abc123 saying Great question!` | Posts a manual reply |
| `regenerate facebook reply for comment abc123` | Re-runs AI on that comment with current settings |

---

## Block List

| Command | What happens |
|---------|-------------|
| `block @username` | Adds @username to block list — bot ignores their comments |
| `unblock @username` | Removes @username from block list |
| `show blocked facebook users` | Lists all blocked accounts |

---

## Viral Intelligence

Reaction-Weighted Intelligence learns from your top-performing posts and uses that context to generate better replies.

```
turn on viral intelligence
```

---

## Reviews (Facebook only)

Automate replies to Google and Facebook business reviews.

| Command | What happens |
|---------|-------------|
| `show facebook reviews` | Recent business reviews |
| `show facebook review drafts` | Pending AI-drafted review replies |
| `reply to review [id] saying [text]` | Post or update a review reply |
| `generate reply for review [id]` | AI-generates a review reply |
| `feedback on review reply [id]` | Submit thumbs-up/down on a review reply |
| `show facebook reviews analytics` | Review response rate and sentiment stats |
| `show facebook reviews settings` | View review reply configuration |
| `update facebook reviews settings` | Update review reply configuration |

---

## Security Audits

View recent prompt-injection and system-leak attempts caught by SocialConductor's AI filters.

```
show facebook security audits
```

Returns the most recent attempts with timestamps, the blocked content, and which filter caught it.

---

## Webhook Base URL
```
https://podium.socialconductor.ai/api/openclaw/
```
