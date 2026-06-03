# AI Teaching & Prompts

SocialConductor learns your voice through teaching examples and lets you fine-tune its system prompts. Replace `[platform]` with `facebook`, `youtube`, or `tiktok`.

---

## Teaching Examples

Teaching examples train the AI to match your preferred tone and style. There are two types:
- ⭐ **Star examples** — replies you loved, the AI should emulate
- 👎 **Bad examples** — replies you hated, the AI should avoid

### View Examples
```
show facebook teaching examples
show youtube teaching examples
show tiktok teaching examples
```

### Add an Example
After seeing a reply in your logs that you want to use as a teaching example:
```
add this comment to facebook teaching examples
add this comment to youtube teaching examples
add this comment to tiktok teaching examples
```

The AI uses these examples as few-shot context on every reply generation, weighted by semantic similarity to the current comment.

---

## System Prompts

Your system prompt tells the AI who you are, what your brand voice sounds like, and how to respond.

SocialConductor supports **A/B prompt variants** — you can run two different prompts simultaneously and compare performance.

### View Current Prompts
```
show facebook prompt
show youtube prompt
show tiktok prompt
```

### Update Prompts
```
update facebook prompt
update youtube prompt
update tiktok prompt
```

You'll be prompted to provide the new prompt text for variant A and/or B.

---

## Magic Prompt

Magic Prompt auto-generates a system prompt by reading your live social media page profile — bio, about section, categories, mission statement — via the platform API.

```
generate facebook magic prompt
generate youtube magic prompt
generate tiktok magic prompt
```

Optional parameters you can provide:
- **Voice** — describe your brand voice (e.g. "friendly and professional")
- **Audience** — describe your target audience (e.g. "train enthusiasts 35-65")
- **Avoid** — things the AI should never say or do

This is the fastest way to get a strong starting prompt without writing one from scratch.

---

## Advanced Settings

Advanced settings give you fine-grained control over AI behavior.

### View Settings
```
show facebook advanced settings
show youtube advanced settings
show tiktok advanced settings
```

### Update Settings
```
update facebook advanced settings
update youtube advanced settings
update tiktok advanced settings
```

Common advanced settings include:
- Reply length limits
- Gate sensitivity thresholds
- Lead detection keywords
- Conversation depth limits
- Knowledge tier configuration
- Thread bait behavior
- Away mode rules

---

## Tips for Better AI Replies

1. **Start with Magic Prompt** — it reads your actual page profile and builds a contextually accurate prompt automatically
2. **Add star examples early** — even 5-10 examples significantly improve reply quality
3. **Mark bad replies** — use the feedback system to flag replies you don't like; the AI learns from negatives too
4. **Use A/B testing** — run two prompt variants for 1-2 weeks, then check A/B stats to see which performs better
5. **Review sentiment trend** — a dip in positive sentiment often means your prompt needs tuning
