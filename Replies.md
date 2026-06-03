# Replies

---

## Manual Replies

Post a reply to any comment directly from Claude or OpenClaw, bypassing the AI.

```
reply to facebook comment abc123 saying Great question!
reply to youtube comment abc123 saying Thanks for watching!
reply to tiktok comment abc123 saying Great video!
```

Replace `abc123` with the actual comment ID from your logs.

> **TikTok note:** TikTok manual replies are posted via Playwright (browser automation) since TikTok has no public reply API. The reply is queued as an async job.

---

## Checking TikTok Reply Status

Because TikTok replies run asynchronously, use this to check if your reply was posted:

```
check tiktok reply status [job_id]
```

The `job_id` is returned when you post the reply. Possible statuses:
- `queued` — waiting to run
- `running` — Playwright is posting it now
- `completed` — reply was posted successfully
- `failed` — something went wrong (check dashboard for details)

---

## Regenerating AI Replies

If you're not happy with an AI-generated reply in your logs or draft queue, you can regenerate it using your current settings.

```
regenerate facebook reply for comment abc123
regenerate youtube reply for comment abc123
regenerate tiktok reply for comment abc123
```

This re-runs the full AI pipeline on that comment:
- Fetches current post/video context
- Applies current system prompt
- Pulls fresh teaching examples via semantic similarity
- Applies current gate and vibe settings
- Returns a new reply (does not auto-post — goes to draft or prompts you to confirm)

---

## Reply IDs

To find a comment ID for manual reply or regeneration, use the logs commands:

```
show recent facebook comments
show recent youtube comments
show recent tiktok comments
```

Each log entry includes the comment ID (`fb_id` or internal ID) you can pass to the reply commands.
