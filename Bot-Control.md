# Bot Control

These commands work on all three platforms. Replace `[platform]` with `facebook`, `youtube`, or `tiktok`.

---

## Check Status

Get a full overview of your bot — mode, plan, trial status, daily usage, and last 3 replies.

```
check my facebook bot
check my youtube bot
check my tiktok bot
```

**Returns:**
- Current mode (live / simulation / hold)
- Plan type and trial status
- Replies used today vs daily limit
- Last 3 AI replies posted

---

## Pause & Resume

### Pause (Hold ON)
Stops AI replies immediately. Comments continue to be received but no replies are sent.

```
pause my facebook bot
pause my youtube bot
pause my tiktok bot
```

### Resume (Hold OFF)
Resumes AI replies from where they left off.

```
resume my facebook bot
resume my youtube bot
resume my tiktok bot
```

---

## Enable & Disable

Fully turns the auto-reply system on or off.

```
enable facebook bot
disable facebook bot

enable youtube bot
disable youtube bot

enable tiktok bot
disable tiktok bot
```

> **Pause vs Disable:** Pause temporarily holds replies (bot stays connected). Disable fully turns off auto-reply. Use pause for short breaks, disable for longer periods.

---

## Simulation Mode

Simulation mode generates AI replies but does not post them. Use this to preview what the bot would say without it going live.

### Turn On
```
facebook simulation mode on
youtube simulation mode on
tiktok simulation mode on
```

### Turn Off
```
facebook simulation mode off
youtube simulation mode off
tiktok simulation mode off
```

> **New accounts:** Facebook bots start in simulation mode until you accept the Terms of Service at https://podium.socialconductor.ai/terms

---

## Response Speed (YouTube & TikTok)

Controls how quickly the bot replies after a comment is detected.

```
fast youtube response mode
aggressive youtube response mode
conservative youtube response mode

fast tiktok response mode
aggressive tiktok response mode
conservative tiktok response mode
```

| Mode | Behavior |
|------|----------|
| `aggressive` | Replies as fast as possible |
| `fast` | Quick replies with minimal delay |
| `conservative` | Longer delay — appears more human |

---

## View Connected Pages (Facebook only)

See all Facebook/Instagram pages linked to your account, with their status and plan.

```
show my facebook pages
```
