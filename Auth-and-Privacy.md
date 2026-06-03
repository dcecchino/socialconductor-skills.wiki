# Auth & Privacy

---

## How API Keys Are Issued

SocialConductor API keys are **generated automatically** when you run a `connect` command — you never fetch them from a settings page or copy-paste them manually.

The flow:
1. You say `connect my facebook page` (or youtube/tiktok)
2. OpenClaw sends your anonymous `openclaw_user_id` to `POST /api/openclaw/register`
3. SocialConductor generates a cryptographically random key (`secrets.token_urlsafe(32)`)
4. The key is **SHA-256 hashed** and only the hash is stored server-side
5. The plaintext key is returned once to OpenClaw, which stores it locally
6. Every subsequent API call sends it as `Authorization: Bearer <key>`

> The server responds with: **"Save this key — it will not be shown again."** OpenClaw handles this automatically. If you ever lose the key, re-run `connect` to issue a new one.

---

## Environment Variables (Advanced / Manual Use)

If you're calling the API directly (not through OpenClaw), set your keys as environment variables:

```bash
export SC_FB_API_KEY=your_facebook_key       # Facebook / Instagram
export SC_YT_API_KEY=your_youtube_key        # YouTube
export SC_TIKTOK_API_KEY=your_tiktok_key     # TikTok
```

These map to the Bearer tokens issued by the `connect` flow. You only need these if you're building a custom integration — OpenClaw users never need to set them manually.

---

## Key Storage

| Where | What's stored |
|-------|--------------|
| OpenClaw (local) | Plaintext key — used for Bearer auth on every call |
| SocialConductor server | SHA-256 hash only — plaintext never stored remotely |

---

## Registration Endpoints

| Platform | Register Endpoint |
|----------|------------------|
| Facebook / Instagram | `https://podium.socialconductor.ai/api/openclaw/register` |
| YouTube | `https://studio.socialconductor.ai/api/openclaw/register` |
| TikTok | `https://violin.socialconductor.ai/api/openclaw/register` |

**Request:**
```json
POST /api/openclaw/register
{ "openclaw_user_id": "your-anonymous-id" }
```

**Response:**
```json
{
  "api_key": "generated-plaintext-key",
  "status": "registered",
  "message": "Save this key — it will not be shown again."
}
```

---

## OAuth Token Storage

After completing the browser OAuth flow, your social platform tokens (Facebook access token, Google OAuth token, TikTok session) are:

- **Encrypted at rest** using Fernet symmetric encryption before database storage
- **Never exposed** in API responses
- **Stored server-side only** — never in your local environment
- Scoped to your tenant — completely isolated from all other accounts

---

## Multi-Tenancy Isolation

SocialConductor is a multi-tenant platform. Every database query is scoped to your `page_id` and `user_id`. Cross-tenant data access is architecturally impossible through the API.

---

## Data Privacy

When you run `connect`, OpenClaw sends only:
```json
{ "openclaw_user_id": "..." }
```

**No chat history, personal data, or agent context is ever transmitted during registration.**

---

## Privacy Policy & Terms

- Privacy policy: [socialconductor.ai/privacy](https://www.socialconductor.ai/privacy)
- Terms of service: [socialconductor.ai/terms](https://www.socialconductor.ai/terms)