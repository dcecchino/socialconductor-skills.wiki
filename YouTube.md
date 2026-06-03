# YouTube

---

## Account Requirements

> ⚠️ **A Google account alone is not enough.**

You need an active **YouTube channel** created at [youtube.com](https://youtube.com). Any standard creator channel works — no business setup required.

---

## Setup (First Time)

```
connect my youtube channel
```

OpenClaw registers you and sends a one-time browser link. Open it, sign in with Google (~30 seconds), close the tab. All YouTube commands are now active.

### Trial
New accounts get a **7-day free trial** with up to **30 AI replies per day**.
After the trial: [studio.socialconductor.ai/upgrade](https://studio.socialconductor.ai/upgrade)

---

## Bot Control

| Command | What happens |
|---------|-------------|
| `check my youtube bot` | Mode, plan, daily usage, last 3 replies |
| `pause my youtube bot` | Hold ON — replies stop |
| `resume my youtube bot` | Hold OFF — replies resume |
| `enable youtube bot` | Turns on auto-reply |
| `disable youtube bot` | Turns off auto-reply |
| `youtube simulation mode on` | Replies generated but not posted |
| `youtube simulation mode off` | Bot posts for real |
| `fast youtube response mode` | Sets reply delay to fast |
| `aggressive youtube response mode` | Sets reply delay to aggressive |
| `conservative youtube response mode` | Sets reply delay to conservative |

---

## Comment Logs

| Command | What happens |
|---------|-------------|
| `show recent youtube comments` | Last 5 log entries |
| `show posted youtube comments` | Only successfully posted replies |
| `show youtube skipped comments` | Comments filtered by gates |
| `show youtube leads` | Lead-flagged comments |
| `show comment detail for [id] on youtube` | Full context, vibe, gate details for a comment |

---

## Replies

| Command | What happens |
|---------|-------------|
| `reply to youtube comment abc123 saying Great question!` | Posts a manual reply |
| `regenerate youtube reply for comment abc123` | Re-runs AI on that comment with current settings |

---

## Video Management

SocialConductor polls your videos for new comments. This section lets you manage which videos are being monitored.

| Command | What happens |
|---------|-------------|
| `show my youtube videos` | All videos with polling status |
| `show stale youtube videos` | Videos with no recent comment activity |
| `reactivate youtube video abc123` | Resumes polling a stale video |

> **Stale videos** are automatically deprioritized after a period of inactivity to conserve YouTube API quota. Use `reactivate` to bring them back into the polling rotation.

---

## Community / Reviews Settings

```
show youtube reviews settings
update youtube reviews settings
```

---

## Webhook Base URL
```
https://studio.socialconductor.ai/api/openclaw/
```
