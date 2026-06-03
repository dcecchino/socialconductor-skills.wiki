# Getting Started

This page walks you through signing up, getting your API keys, and connecting your first platform.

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

No business account or special setup required. Your account just needs to be active and able to post/comment.

---

## Step 3 — Get Your API Keys

Your SocialConductor API keys are generated from each platform's dashboard — they are **not** your Meta, Google, or TikTok passwords.

1. Log in to the dashboard for each platform you want to use
2. Go to **Account Settings → API Keys**
3. Copy your key for that platform

You only need keys for the platforms you plan to use.

---

## Step 4 — Set Environment Variables

Set your keys as environment variables so Claude Code or OpenClaw can authenticate:

```bash
export SC_FB_API_KEY=your_facebook_key       # Facebook / Instagram
export SC_YT_API_KEY=your_youtube_key        # YouTube
export SC_TIKTOK_API_KEY=your_tiktok_key     # TikTok
```

To make these permanent, add them to your `~/.zshrc` or `~/.bashrc`.

---

## Step 5 — Connect Your Accounts

Run the connect command for each platform. This triggers an OAuth flow that links your social account to SocialConductor.

**Facebook / Instagram:**
```
connect my facebook page
```
OpenClaw sends you a browser link. Open it, log in with Facebook (~30 seconds), close the tab.

> **Important:** You must also accept the SocialConductor Terms of Service at **https://podium.socialconductor.ai/terms** before the bot can post live replies. Until then it runs in simulation mode.

**YouTube:**
```
connect my youtube channel
```
OpenClaw sends you a browser link. Open it, sign in with Google (30 seconds), close the tab.

**TikTok:**
```
connect my tiktok account
```
OpenClaw sends you a browser link. Open it, scan the TikTok QR code with your phone, close the tab.

> **TikTok note:** The QR link expires in 15 minutes. Open it promptly.

---

## Free Trial

New accounts get a **7-day free trial** with up to **30 AI replies per day** per platform.

After the trial:
- Facebook / Instagram: [podium.socialconductor.ai/upgrade](https://podium.socialconductor.ai/upgrade)
- YouTube: [studio.socialconductor.ai/upgrade](https://studio.socialconductor.ai/upgrade)
- TikTok: [violin.socialconductor.ai/upgrade](https://violin.socialconductor.ai/upgrade)

---

## Next Steps

- [Installation](Installation) — Install the Claude Code plugin or OpenClaw skill
- [Bot Control](Bot-Control) — Pause, resume, check status
- [Facebook & Instagram](Facebook-Instagram) — Full FB/IG command reference
- [YouTube](YouTube) — Full YouTube command reference
- [TikTok](TikTok) — Full TikTok command reference
