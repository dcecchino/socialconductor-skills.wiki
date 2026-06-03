# Business Reviews

SocialConductor can automate replies to your Facebook and Google business reviews using the same AI that powers your comment automation. This feature is available on **Facebook/Instagram** only.

---

## View Reviews

```
show facebook reviews
```

Returns recent business reviews with star rating, reviewer name, review text, and current reply status.

---

## View Review Drafts

```
show facebook review drafts
```

Shows pending AI-drafted review replies waiting for your approval before being posted.

---

## Generate an AI Reply

Have the AI draft a reply to a specific review:

```
generate reply for review [id]
```

The AI reads the review text, star rating, and your business profile to craft an appropriate response.

---

## Post a Review Reply

Post or update a reply to a specific review:

```
reply to review [id] saying Thank you for your feedback! We appreciate your support.
```

You can also update an existing reply by running this command again with new text.

---

## Delete a Review Reply

To remove a reply you've already posted:
```
reply to review [id] saying [leave blank or say "delete"]
```

Or use the dashboard at [podium.socialconductor.ai](https://podium.socialconductor.ai).

---

## Submit Feedback on AI Replies

Help train the AI by rating its review replies:

```
feedback on review reply [id]
```

You'll be prompted to give a thumbs-up or thumbs-down. This feeds into the AI's learning system.

---

## Reviews Analytics

```
show facebook reviews analytics
```

**Returns:**
- Response rate (% of reviews that have replies)
- Average response time
- Sentiment breakdown of incoming reviews
- Rating distribution

---

## Reviews Settings

```
show facebook reviews settings
update facebook reviews settings
```

Configurable options include:
- Auto-reply on/off
- Minimum star rating to auto-reply to
- Reply tone (professional, friendly, apologetic)
- Custom response templates for specific star ratings
