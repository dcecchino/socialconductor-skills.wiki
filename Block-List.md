# Block List

Blocked users are permanently ignored by the bot — their comments will never receive an AI reply.

Available on **Facebook/Instagram** and **TikTok**. YouTube does not have a block list (use YouTube's native block feature instead).

---

## Block a User

```
block @username
```

The bot will immediately stop responding to any comments from that user. Works across Facebook and Instagram if both are connected to the same page.

---

## Unblock a User

```
unblock @username
```

The bot will resume responding to their comments after the next poll cycle.

---

## View Block List

```
show blocked facebook users
show blocked tiktok users
```

Returns a list of all currently blocked accounts with the date they were blocked.

---

## When to Use Blocking

- **Spam accounts** — persistent low-quality or promotional comments
- **Trolls** — users who repeatedly post hostile or disruptive comments
- **Competitors** — competitor accounts probing your comment section
- **Bots** — accounts that appear automated

> **Tip:** Gate 0 (spam detection) catches most bots automatically. The block list is for accounts that pass spam detection but you still don't want the bot engaging with.
