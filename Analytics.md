# Analytics

SocialConductor provides deep analytics across all three platforms powered by Gemini AI. Replace `[platform]` with `facebook`, `youtube`, or `tiktok`.

---

## Daily Analytics

Basic daily stats — reply counts, usage, trends.

```
show my facebook daily analytics
show my youtube daily analytics
show my tiktok daily analytics
```

**Returns:**
- Total replies today vs daily limit
- Replies posted vs skipped
- Gate breakdown (what filtered comments)
- Daily trend vs previous period

---

## Enhanced Analytics

Deep engagement and quality metrics.

```
show facebook enhanced analytics
show youtube enhanced analytics
show tiktok enhanced analytics
```

**Returns:**
- Reply quality scores
- Edit rate (how often you edited AI replies before posting)
- Star/bad example ratios
- Engagement depth metrics

---

## AI Insights

Gemini-generated narrative summary of your page performance.

```
show facebook ai insights
show youtube ai insights
show tiktok ai insights
```

**Returns:**
- AI-written performance summary
- Strengths and weaknesses identified
- Recommended actions
- Top performing content highlights

---

## Performance Insights

```
show facebook performance insights
show youtube performance insights
show tiktok performance insights
```

A condensed Gemini-powered overview focused on core metrics.

---

## Sentiment Trend

Daily breakdown of comment sentiment over the last 30 days.

```
show facebook sentiment trend
show youtube sentiment trend
show tiktok sentiment trend
```

**Returns:**
- Day-by-day positive / neutral / negative breakdown
- Overall sentiment direction
- Spike days flagged

---

## A/B Stats

If you have A/B prompt variants configured, this shows which is performing better.

```
show facebook ab stats
show youtube ab stats
show tiktok ab stats
```

**Returns:**
- Variant A vs Variant B reply counts
- Engagement comparison
- Recommended winner

---

## Commenter Profile

Full 90-day history for a specific commenter across your content.

```
show commenter profile for @username on facebook
show commenter profile for @username on youtube
show commenter profile for @username on tiktok
```

**Returns:**
- All comments by that user in the last 90 days
- Sentiment history
- Lead flag history
- Reply history

---

## Comment Detail

Full context for a single comment — post context, vibe score, gate decisions.

```
show comment detail for abc123 on facebook
show comment detail for abc123 on youtube
show comment detail for abc123 on tiktok
```

**Returns:**
- Original comment text
- Post/video context
- Vibe score
- Which gates fired and why
- AI reply that was generated (or why it was skipped)
