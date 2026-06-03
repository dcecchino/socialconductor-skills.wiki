# TikTok

---

## Account Requirements

> ✅ **Any standard creator account works.**

No business account or special setup required. Your TikTok account just needs to be active and able to post and comment.

---

## Setup (First Time)

```
connect my tiktok account
```

OpenClaw sends you a browser link. Open it on your phone or computer, scan the TikTok QR code, close the tab. All TikTok commands are now active.

> **QR note:** The link expires in **15 minutes**. Open it promptly. TikTok login requires a real browser — OpenClaw cannot embed the QR in chat.

### Trial
New accounts get a **7-day free trial** with up to **30 AI replies per day**.
After the trial: [violin.socialconductor.ai/upgrade](https://violin.socialconductor.ai/upgrade)

Expired trial channels are automatically removed from polling.

---

## Bot Control

| Command | What happens |
|---------|-------------|
| `check my tiktok bot` | Mode, plan, trial status, daily usage, last 3 replies |
| `pause my tiktok bot` | Hold ON — replies stop |
| `resume my tiktok bot` | Hold OFF — replies resume |
| `enable tiktok bot` | Turns on auto-reply |
| `disable tiktok bot` | Turns off auto-reply |
| `tiktok simulation mode on` | Replies generated but not posted |
| `tiktok simulation mode off` | Bot posts for real |
| `fast tiktok response mode` | Sets reply delay to fast |
| `aggressive tiktok response mode` | Sets reply delay to aggressive |
| `conservative tiktok response mode` | Sets reply delay to conservative |

---

## Comment Logs

| Command | What happens |
|---------|-------------|
| `show recent tiktok comments` | Last 5 log entries |
| `show posted tiktok comments` | Only successfully posted replies |
| `show tiktok skipped comments` | Comments filtered by gates |
| `show tiktok leads` | Lead-flagged comments |
| `show comment detail for [id] on tiktok` | Full context, vibe, gate details for a comment |

---

## Replies

TikTok replies are posted via Playwright (browser automation) since TikTok does not have a public comment reply API.

| Command | What happens |
|---------|-------------|
| `reply to tiktok comment abc123 saying Great video!` | Queues a manual reply via Playwright |
| `check tiktok reply status [job_id]` | Poll the status of an async reply job |
| `regenerate tiktok reply for comment abc123` | Re-runs AI on that comment with current settings |

> **Async replies:** Because Playwright runs in the background, replies are queued as jobs. Use `check tiktok reply status [job_id]` to see if the reply was posted successfully.

---

## Block List

| Command | What happens |
|---------|-------------|
| `block @username` | Adds @username to block list |
| `unblock @username` | Removes @username from block list |
| `show blocked tiktok users` | Lists all blocked accounts |

---

## Video Management

| Command | What happens |
|---------|-------------|
| `show my tiktok videos` | All videos with polling status |
| `show stale tiktok videos` | Videos with no recent activity |
| `reactivate tiktok video abc123` | Resumes polling a stale video |

---

## Webhook Base URL
```
https://violin.socialconductor.ai/api/openclaw/
```
