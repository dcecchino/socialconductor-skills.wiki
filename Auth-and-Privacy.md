# Auth & Privacy

---

## API Keys

Your SocialConductor API keys (`SC_FB_API_KEY`, `SC_YT_API_KEY`, `SC_TIKTOK_API_KEY`) are generated from each platform's dashboard. They are **not** your Meta, Google, or TikTok passwords or OAuth tokens.

Each platform has its own key:

| Platform | Environment Variable | Dashboard |
|----------|---------------------|-----------|
| Facebook / Instagram | `SC_FB_API_KEY` | podium.socialconductor.ai |
| YouTube | `SC_YT_API_KEY` | studio.socialconductor.ai |
| TikTok | `SC_TIKTOK_API_KEY` | violin.socialconductor.ai |

You only need keys for platforms you use.

---

## How Authentication Works

Every API call sends your key as a Bearer token:

```
Authorization: Bearer <your_api_key>
```

Keys are **SHA-256 hashed** before server-side storage. The plaintext key is never saved remotely — only the hash is stored for verification.

---

## Registration Flow

When you run a `connect` command, OpenClaw sends only a secure anonymous identifier to SocialConductor:

```json
{ "openclaw_user_id": "..." }
```

This is sent to `POST /api/openclaw/register` to generate a one-time browser OAuth link.

**No chat history, personal data, or agent context is ever transmitted during registration.**

---

## Registration Endpoints

| Platform | Register Endpoint |
|----------|------------------|
| Facebook / Instagram | `https://podium.socialconductor.ai/api/openclaw/register` |
| YouTube | `https://studio.socialconductor.ai/api/openclaw/register` |
| TikTok | `https://violin.socialconductor.ai/api/openclaw/register` |

---

## OAuth Token Storage

After completing the browser OAuth flow, your social platform tokens (Facebook access token, Google OAuth token, TikTok session) are:

- **Encrypted at rest** using Fernet symmetric encryption before database storage
- **Never exposed** in API responses
- **Stored server-side** only — never in your local environment
- Tied to your tenant record and isolated from all other tenants

---

## Multi-Tenancy Isolation

SocialConductor is a multi-tenant platform. Every database query is scoped to your `page_id` and `user_id`. Cross-tenant data access is architecturally impossible through the API — there is no shared state between accounts.

---

## Privacy Policy

Full privacy policy: [socialconductor.ai/privacy](https://www.socialconductor.ai/privacy)
Terms of service: [socialconductor.ai/terms](https://www.socialconductor.ai/terms)
