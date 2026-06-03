# Comment Logs & Leads

---

## Viewing Logs

### All Recent Comments
Shows the last 5 log entries — all comment activity regardless of outcome.

```
show recent facebook comments
show recent youtube comments
show recent tiktok comments
```

### Posted Replies Only
Shows only comments where a reply was successfully posted.

```
show posted facebook comments
show posted youtube comments
show posted tiktok comments
```

### Skipped Comments
Shows comments that the bot received but did not reply to, along with the reason (gate that fired).

```
show facebook skipped comments
show youtube skipped comments
show tiktok skipped comments
```

Common skip reasons:
- **Gate 0** — comment detected as spam or bot
- **Gate 1** — comment too short or low-signal
- **Gate 2** — hostile or abusive content
- **Gate 3** — legal or sensitive topic
- **Gate 4** — competitor mention
- **Manual reply detected** — you already replied manually

---

## Leads

Lead-flagged comments are ones that contain buying signals — mentions of price, purchasing intent, availability questions, or direct inquiries.

```
show my facebook leads
show youtube leads
show tiktok leads
```

**Returns:**
- The comment text
- The commenter's username
- The post/video it appeared on
- Timestamp
- Lead confidence score

### Why Leads Matter

Lead comments deserve personal attention. SocialConductor flags them so you can follow up directly rather than leaving it to the AI auto-reply.

---

## Comment Detail

Get the full picture on any individual comment — context, vibe score, gate decisions, and what the AI did with it.

```
show comment detail for abc123 on facebook
show comment detail for abc123 on youtube
show comment detail for abc123 on tiktok
```

**Returns:**
- Original comment text
- Post/video context and description
- Vibe score (tone of the comment)
- Gate evaluation — which gates fired and why
- AI-generated reply (or skip reason)
- Whether the reply was posted, held in draft, or skipped

---

## Commenter Profile

See everything SocialConductor knows about a specific commenter — their full 90-day history across your content.

```
show commenter profile for @username on facebook
show commenter profile for @username on youtube
show commenter profile for @username on tiktok
```

**Returns:**
- All comments in the last 90 days
- Sentiment history
- Lead flag history
- How the bot has responded to them over time
