# Video Management

SocialConductor polls your YouTube and TikTok videos for new comments. This page covers how to manage which videos are being monitored.

---

## View All Videos

See all videos currently in the polling rotation with their status.

```
show my youtube videos
show my tiktok videos
```

**Returns:**
- Video title and ID
- Polling status (active / stale / paused)
- Last comment activity timestamp
- Reply count

---

## Stale Videos

Videos with no recent comment activity are automatically marked as stale to conserve API quota. Stale videos are deprioritized but not removed.

```
show stale youtube videos
show stale tiktok videos
```

**Returns:**
- Videos that haven't had new comments in the threshold period
- Last activity date
- Total comment/reply count

---

## Reactivate a Stale Video

Bring a stale video back into the active polling rotation:

```
reactivate youtube video abc123
reactivate tiktok video abc123
```

Replace `abc123` with the video ID from your stale videos list.

Use this when:
- You've promoted an older video and expect new traffic
- A video went viral after a long dormant period
- You linked an old video in a new post

---

## YouTube API Quota

SocialConductor manages YouTube API quota carefully using:
- Advisory locks to prevent duplicate polling jobs
- Automatic backoff when quota is running low
- Stale video deprioritization to conserve daily quota

If you're on a high-volume channel and hitting quota limits, contact support to discuss per-channel GCP credential isolation.
