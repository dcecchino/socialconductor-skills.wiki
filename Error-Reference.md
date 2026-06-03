# Error Reference

---

## Error Codes

| Error Code | Meaning | Fix |
|------------|---------|-----|
| `unauthorized` | API key missing or invalid | Check your `SC_*_API_KEY` environment variable is set correctly |
| `trial_expired` | 7-day trial has ended | Upgrade at the platform's `/upgrade` page |
| `no_page` | Platform not linked yet | Run `connect my facebook/youtube/tiktok account` |
| `terms_required` | Terms of service not accepted | Visit [podium.socialconductor.ai/terms](https://podium.socialconductor.ai/terms) |
| `rate_limited` | Platform API rate-limited this channel | Bot resumes automatically — no action needed |
| `reply_failed` | Reply attempt failed | Check the platform dashboard for details |

---

## unauthorized

Your API key is missing, expired, or incorrect.

**Fix:**
```bash
# Verify your key is set
echo $SC_FB_API_KEY
echo $SC_YT_API_KEY
echo $SC_TIKTOK_API_KEY
```

If empty, set it:
```bash
export SC_FB_API_KEY=your_key_here
```

Get your key from the platform dashboard under **Account Settings → API Keys**.

---

## trial_expired

Your 7-day free trial has ended.

**Fix:** Upgrade at:
- Facebook: [podium.socialconductor.ai/upgrade](https://podium.socialconductor.ai/upgrade)
- YouTube: [studio.socialconductor.ai/upgrade](https://studio.socialconductor.ai/upgrade)
- TikTok: [violin.socialconductor.ai/upgrade](https://violin.socialconductor.ai/upgrade)

---

## no_page

Your social account hasn't been linked to SocialConductor yet.

**Fix:** Run the connect command:
```
connect my facebook page
connect my youtube channel
connect my tiktok account
```

---

## terms_required

You haven't accepted the SocialConductor Terms of Service. The bot runs in simulation mode until you do.

**Fix:** Visit [podium.socialconductor.ai/terms](https://podium.socialconductor.ai/terms) — takes 30 seconds.

---

## rate_limited

The social platform (Meta, Google, or TikTok) has temporarily rate-limited your channel's API access. This is handled automatically.

**Fix:** No action needed. The bot backs off and resumes when the rate limit window resets. You'll see normal operation resume within minutes to an hour depending on the platform.

---

## reply_failed

A reply attempt did not complete successfully.

**Fix:**
1. Check the platform dashboard for the specific error detail
2. Try posting the reply manually: `reply to [platform] comment [id] saying [text]`
3. For TikTok, check the async job status: `check tiktok reply status [job_id]`
4. If persistent, contact support@socialconductor.ai
