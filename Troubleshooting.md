# Troubleshooting

---

## Bot is not replying to comments

**Check 1 — Is the bot enabled?**
```
check my facebook bot
```
Look for `hold: true` or `enabled: false` in the response.

**Fix:**
```
resume my facebook bot
enable facebook bot
```

**Check 2 — Simulation mode?**
If `simulate_mode: true`, the bot is generating replies but not posting them.

**Fix:**
```
facebook simulation mode off
```

**Check 3 — Terms not accepted (Facebook)?**
If you see `terms_required` errors, visit [podium.socialconductor.ai/terms](https://podium.socialconductor.ai/terms).

**Check 4 — Trial expired?**
```
check my facebook bot
```
If `trial_expired`, upgrade at the platform's `/upgrade` page.

**Check 5 — Comments being skipped?**
```
show facebook skipped comments
```
If all comments are being skipped, a gate may be too aggressive. Check your advanced settings.

---

## "no_page" error

Your social account isn't linked.

**Fix:**
```
connect my facebook page
connect my youtube channel
connect my tiktok account
```

---

## "unauthorized" error

Your API key isn't set or is incorrect.

**Fix:**
```bash
echo $SC_FB_API_KEY   # should print your key
```

If blank:
```bash
export SC_FB_API_KEY=your_key_here
```

Get your key from the dashboard under **Account Settings → API Keys**.

---

## TikTok QR code expired

The TikTok login link expires in 15 minutes.

**Fix:** Run the connect command again to get a fresh link:
```
connect my tiktok account
```

---

## TikTok reply not posting

TikTok replies run async via Playwright. Check the job status:

```
check tiktok reply status [job_id]
```

If `failed`:
1. Try posting again: `reply to tiktok comment [id] saying [text]`
2. Check if the video is still available
3. Check if the comment still exists (it may have been deleted)

---

## YouTube quota errors

If YouTube API quota is exhausted, the bot will pause and resume automatically the next day. To reduce quota usage:

1. Let stale videos stay stale — don't force-reactivate old videos
2. Reduce polling frequency in your advanced settings
3. Contact support if you're a high-volume channel

---

## Plugin not working in Claude Code

**Check installation:**
```
/plugin list
```

If `socialconductor-plugin` isn't listed:
```
/plugin marketplace add dcecchino/socialconductor-skills
/plugin install socialconductor-plugin@socialconductor-skills
```

**Check API keys are set:**
```bash
echo $SC_FB_API_KEY
echo $SC_YT_API_KEY
echo $SC_TIKTOK_API_KEY
```

---

## OpenClaw skill not found

**Reinstall:**
```bash
clawhub install socialconductor-skill
```

**Verify:**
```bash
clawhub inspect socialconductor-skill
```

---

## Still stuck?

- 📧 Email: support@socialconductor.ai
- 🌐 Dashboard: [socialconductor.ai](https://socialconductor.ai)
- 📱 iOS App: [App Store](https://apps.apple.com/us/app/socialconductor/id6764723628)
