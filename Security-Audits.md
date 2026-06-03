# Security Audits

SocialConductor runs a multi-layer prompt injection defense system on every incoming comment before the AI processes it. The security audit log shows you what it caught.

Available on **Facebook/Instagram** only.

---

## View Security Audits

```
show facebook security audits
```

**Returns:**
- Recent prompt-injection attempts
- System-leak attempts
- The blocked content (sanitized)
- Which filter layer caught it
- Timestamp

---

## How the Defense System Works

SocialConductor uses a three-layer prompt injection defense:

**Layer 1 — Pre-filter (Gate 0.5)**
Scans incoming comment text for injection patterns before the AI ever sees it. Blocks comments containing:
- Attempts to override the system prompt
- "Ignore previous instructions" style attacks
- Role-play jailbreaks
- System prompt extraction attempts

**Layer 2 — Contextual Gate**
Even if Layer 1 passes a comment, the AI's context window is structured to prevent injected instructions from taking effect. The system prompt is privileged and cannot be overridden by comment content.

**Layer 3 — Output Scanner**
After the AI generates a reply, the output is scanned before posting. If the reply contains anything that suggests the prompt was compromised (e.g. it reveals system instructions, or responds to an injection), the reply is blocked and flagged.

---

## What to Do When You See Audit Entries

Most audit entries are low-risk — curious users testing the bot or copy-paste spam. However if you see:
- Repeated attempts from the same account → add them to the block list
- Sophisticated injection attempts → contact support@socialconductor.ai
- Entries where the reply was partially generated before being blocked → the output scanner caught it, your data is safe
