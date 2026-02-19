---

## 4. Discover — Ranking & Eligibility Logic

### 4.1 Influencer Eligibility

Only accounts with the **influencer backend flag** are eligible to appear in:
- **Discover Tab** (influencer list)
- **Discover Feed** (video feed)

---

### 4.2 Influencer Ranking Logic (Discover Tab)

**Primary Metric:** Total number of messages sent by users to the influencer (lifetime).

**Sort Order:**
1. `total_messages_sent DESC`
2. Tie-breaker → `last_message_timestamp DESC`
   - *Recent activity = timestamp of the latest message received on any video of that influencer*
```sql
ORDER BY
  total_messages_sent DESC,
  last_message_timestamp DESC
```

---

### 4.3 Video Ranking Logic (Discover Feed)

**Feed Source:** Only videos from influencer accounts.

Videos inherit the same influencer-level ranking. Within each influencer, videos are sorted by recency.
```sql
ORDER BY
  influencer_rank ASC,
  video_upload_timestamp DESC
```

---

### 4.4 Consistency Between Discover Tab & Discover Feed

Influencer order is **identical** across both surfaces. Any change in ranking (due to message count or recency) is reflected simultaneously in the Discover Tab and Discover Feed.

---

### 4.5 Multiple Videos per Influencer

Multiple videos from the same influencer **are allowed** in the Discover Feed. There is no hard cap per influencer.

> **Rationale:** Current influencer supply is limited; showing multiple videos increases content depth and session time.

---

### 4.6 Edge Cases & Fallbacks

| Scenario | Behavior |
|---|---|
| Influencer has zero messages | Ranked below all influencers with ≥1 message; ordered among peers by latest video upload |
| Message count and recency both unavailable | Fallback to `video_upload_timestamp` |