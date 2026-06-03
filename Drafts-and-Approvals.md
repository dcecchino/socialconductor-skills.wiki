# Drafts & Approvals

The draft queue lets you review AI-generated replies before they go live. This is useful when you want human oversight on every response, or when testing a new prompt before going fully automated.

Replace `[platform]` with `facebook`, `youtube`, or `tiktok`.

---

## How Drafts Work

When draft mode is enabled in your platform settings, the AI generates replies but holds them in a queue instead of posting immediately. You review the queue and approve what you want posted.

---

## View Pending Drafts

```
show my facebook pending drafts
show my youtube pending drafts
show my tiktok pending drafts
```

**Returns:**
- List of pending replies waiting for approval
- The original comment each reply responds to
- The AI-generated reply text
- Timestamp of when it was generated

---

## Approve All Drafts

Bulk approve everything in the queue at once:

```
approve all pending facebook drafts
approve all pending youtube drafts
approve all pending tiktok drafts
```

All pending replies are posted immediately.

---

## Approve Individual Drafts

To approve a single draft, use the manual reply command with the same text:

```
reply to facebook comment abc123 saying [the draft text]
```

---

## Regenerate a Draft

If you don't like a generated reply, regenerate it before approving:

```
regenerate facebook reply for comment abc123
```

This re-runs the AI with your current settings and replaces the draft.

---

## When to Use Draft Mode

- **New accounts** — review the first few days of replies to verify tone
- **Sensitive topics** — any time your content covers news, politics, or controversial subjects
- **New prompt** — after updating your system prompt, run in draft mode for a day to verify quality before going live
- **High-value leads** — some users enable draft mode only for lead-flagged comments to personally craft those responses
