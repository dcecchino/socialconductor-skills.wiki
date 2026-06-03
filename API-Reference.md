# API Reference

All routes require `Authorization: Bearer <SC_*_API_KEY>` except `/register`.

Base URLs:
- **Facebook / Instagram:** `https://podium.socialconductor.ai`
- **YouTube:** `https://studio.socialconductor.ai`
- **TikTok:** `https://violin.socialconductor.ai`

---

## Core (All Platforms)

| Method | Route | Description |
|--------|-------|-------------|
| POST | `/api/openclaw/register` | Register OpenClaw user, get API key |
| POST | `/api/openclaw/link_token` | Get one-time browser OAuth link |
| GET | `/api/openclaw/status` | Bot status, plan, usage, recent replies |
| POST | `/api/openclaw/hold` | Pause or resume AI replies |
| GET | `/api/openclaw/logs` | Comment activity log |
| POST | `/api/openclaw/reply` | Post a manual reply |
| POST | `/api/openclaw/regenerate` | Regenerate AI reply for a comment |
| GET | `/api/openclaw/leads` | Lead-flagged comments |
| GET | `/api/openclaw/videos` | Video polling status |
| POST | `/api/openclaw/reactivate` | Reactivate a stale video (YT/TT) |
| GET | `/api/openclaw/drafts` | Pending draft replies |
| POST | `/api/openclaw/approve_bulk` | Bulk approve drafts |
| GET,POST | `/api/openclaw/settings` | Get/update bot settings |
| GET,POST | `/api/openclaw/live_settings` | Get/update live-mode settings |
| POST | `/api/openclaw/register_push_token` | Register device push notification token |
| GET | `/api/openclaw/skill_manifest` | Platform API capability manifest |

---

## Analytics

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/openclaw/analytics` | Daily stats and reply counts |
| GET | `/api/openclaw/analytics/enhanced` | Deep engagement and quality metrics |
| GET | `/api/openclaw/insights` | Gemini-powered performance summary |
| GET | `/api/openclaw/ai_insights` | AI-generated page insights |
| GET | `/api/openclaw/ab_stats` | A/B prompt variant performance |
| GET | `/api/openclaw/sentiment_trend` | Daily sentiment breakdown |
| GET | `/api/openclaw/commenter_profile` | 90-day profile for a specific commenter |
| GET | `/api/openclaw/comment_detail` | Full context and gate info for a comment |

---

## AI Teaching & Prompts

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/openclaw/examples` | Star and bad example lists |
| POST | `/api/openclaw/teach` | Add a teaching example |
| GET,POST | `/api/openclaw/prompt` | View/update A/B system prompts |
| POST | `/api/openclaw/magic_prompt` | Auto-generate prompt from page profile |
| GET,POST | `/api/openclaw/advanced` | View/update advanced AI settings |

---

## Tools & Features

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/openclaw/friends` | Friends / subscribed channels list |
| POST | `/api/openclaw/vacation` | Configure vacation/away mode |
| GET | `/api/openclaw/viral_vault` | Top-performing viral comment examples |

---

## Facebook / Instagram Only

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/openclaw/pages` | All connected pages with status and plan |
| GET | `/api/openclaw/blocked` | Blocked user list |
| POST | `/api/openclaw/block` | Block a user |
| POST | `/api/openclaw/unblock` | Unblock a user |
| GET | `/api/openclaw/security_audits` | Prompt-injection / system-leak audit log |
| GET | `/api/openclaw/reviews` | Business reviews |
| GET | `/api/openclaw/reviews/drafts` | Pending AI-drafted review replies |
| POST,PUT,DELETE | `/api/openclaw/reviews/<id>/reply` | Post, update, or delete a review reply |
| POST | `/api/openclaw/reviews/<id>/generate` | AI-generate a review reply |
| POST | `/api/openclaw/reviews/<id>/feedback` | Thumbs-up/down on a review reply |
| GET | `/api/openclaw/reviews/analytics` | Review response rate and sentiment |
| GET,POST | `/api/openclaw/reviews/settings` | View/update review reply configuration |

---

## TikTok Only

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/openclaw/blocked` | Blocked user list |
| POST | `/api/openclaw/block` | Block a user |
| POST | `/api/openclaw/unblock` | Unblock a user |
| POST | `/api/openclaw/qr_start_link` | Start a TikTok QR login session |
| GET | `/api/openclaw/qr_poll_link` | Poll QR login completion status |
| GET | `/api/openclaw/reply_status/<job_id>` | Poll async Playwright reply job status |

---

## YouTube Only

| Method | Route | Description |
|--------|-------|-------------|
| GET,POST | `/api/openclaw/reviews_settings` | YouTube community/reviews settings |
