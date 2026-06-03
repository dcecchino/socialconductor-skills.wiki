# Viral Vault

The Viral Vault stores your top-performing comment replies — those that generated the most engagement, reactions, and follow-on conversation. The AI uses these as inspiration when generating new replies.

Replace `[platform]` with `facebook`, `youtube`, or `tiktok`.

---

## Open the Viral Vault

```
open the facebook viral vault
open the youtube viral vault
open the tiktok viral vault
```

**Returns:**
- Your top-performing replies ranked by engagement
- The original comment each reply responded to
- Reaction counts, reply depth, and engagement score
- Date and video/post context

---

## How It Works

SocialConductor's **Reaction-Weighted Intelligence** harvests replies that generate above-average engagement and stores them in the vault automatically. These become few-shot examples injected into the AI's context when generating new replies on similar content.

The more content you have, the richer the vault becomes.

---

## Viral Intelligence (Facebook)

On Facebook, you can explicitly enable Reaction-Weighted Intelligence:

```
turn on viral intelligence
```

This activates the harvest pipeline that monitors your replies for viral performance and continuously updates the vault.

---

## Using Vault Examples as Teaching Examples

If you see a vault reply you want to explicitly reinforce, add it as a star teaching example:

```
add this comment to facebook teaching examples
```

This moves it from passive vault context into your active teaching set with higher weight.
