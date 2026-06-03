# Getting Started

This page walks you through signing up, installing the skill, and connecting your first platform.

---

## Step 1 — Sign Up

Create your account at [socialconductor.ai](https://socialconductor.ai).

Each platform has its own dashboard:

| Platform | Dashboard |
|----------|-----------|
| Facebook / Instagram | [podium.socialconductor.ai](https://podium.socialconductor.ai) |
| YouTube | [studio.socialconductor.ai](https://studio.socialconductor.ai) |
| TikTok | [violin.socialconductor.ai](https://violin.socialconductor.ai) |

---

## Step 2 — Account Requirements

Before connecting, make sure you have the right account type for each platform.

### Facebook / Instagram
> ⚠️ **A personal Facebook profile will not work.**

You need:
- A **Facebook Page** (not a personal profile) — set up at [business.facebook.com](https://business.facebook.com)
- Your Page linked to a **Business Manager** or set up as a **Professional Creator Page**
- **Admin or Editor** role on the Page

For Instagram: your Instagram account must be connected to your Facebook Page as a **Professional (Creator or Business)** Instagram account. A standard personal Instagram account will not work.

### YouTube
> ⚠️ **A Google account alone is not enough.**

You need an active **YouTube channel** created at [youtube.com](https://youtube.com). Any standard creator channel works — no business setup required.

### TikTok
> ✅ **Any standard creator account works.**

No business account or special setup required.

---

## Step 3 — Install the Skill

**Claude Code:**
```
/plugin marketplace add dcecchino/socialconductor-skills
/plugin install socialconductor-plugin@socialconductor-skills
```

**OpenClaw / ClawHub:**
```bash
clawhub install socialconductor-skill
```

See [Installation](Installation) for full details.

---

## Step 4 — Connect Your Accounts

Run the connect command for each platform. This does two things automatically:
1. **Issues your API key** — SocialConductor generates a unique Bearer token and OpenClaw stores it locally
2. **Sends you an OAuth link** — opens in your browser to authorize your social account

You never need to copy or paste an API key manually. It's all handled by the connect flow.

### Facebook / Instagram
```
connect my facebook page
```
OpenClaw registers you, generates your API key, and sends a browser link. Open it, log in with Facebook (~30 seconds), close the tab.

> **Important:** Accept the SocialConductor Terms of Service at **https://podium.socialconductor.ai/terms** before the bot can post live replies. Until then it runs in simulation mode and you'll see a `terms_required` reminder.

### YouTube
```
connect my youtube channel
```
OpenClaw registers you and sends a browser link. Open it, sign in with Google (30 seconds), close the tab.

### TikTok
```
connect my tiktok account
```
OpenClaw sends you a browser link. Open it, scan the TikTok QR code with your phone, close the tab.

> **TikTok note:** The QR link expires in **15 minutes**. Open it promptly.

---

## How API Keys Work

SocialConductor API keys are issued automatically by the `connect` command — you never fetch them from a settings page.

When you run `connect`:
1. OpenClaw sends your anonymous `openclaw_user_id` to `POST /api/openclaw/register`
2. SocialConductor generates a `secrets.token_urlsafe(32)` key, hashes it with SHA-256, and stores only the hash
3. The plaintext key is returned once and stored locally by OpenClaw
4. Every subsequent API call sends it as `Authorization: Bearer <key>`

> **"Save this key — it will not be shown again."** This is why the connect flow handles it — if you lose it, re-run `connect` to get a new one.

---

## Free Trial

New accounts get a **7-day free trial** with up to **30 AI replies per day** per platform.

After the trial:
- Facebook: [podium.socialconductor.ai/upgrade](https://podium.socialconductor.ai/upgrade)
- YouTube: [studio.socialconductor.ai/upgrade](https://studio.socialconductor.ai/upgrade)
- TikTok: [violin.socialconductor.ai/upgrade](https://violin.socialconductor.ai/upgrade)

---

## Next Steps

- [Bot Control](Bot-Control) — Pause, resume, check status
- [Facebook & Instagram](Facebook-Instagram) — Full FB/IG command reference
- [YouTube](YouTube) — Full YouTube command reference
- [TikTok](TikTok) — Full TikTok command reference