# BigQuery Queries: Retained User Behavioral Analysis

## Overview

This document contains BigQuery SQL queries to analyze what retained users from Google Ads campaigns are doing in the YRAL app. These queries work with Firebase/GA4 BigQuery export data.

## Prerequisites

- Firebase/GA4 BigQuery export enabled
- Google Ads linked to Firebase/GA4
- Access to `yral-staging` BigQuery project

## Dataset Setup

### Find Your GA4 Dataset ID

```bash
bq ls --project_id=yral-staging
```

Look for a dataset named `analytics_XXXXXXXXX` (where X's are digits). Replace `analytics_XXXXX` in all queries below with your actual dataset name.

### Common Table Definitions

All queries use these standard CTEs:

- **user_cohorts**: Users who installed via Google Ads (identified by `first_open` event with `utm_source=google` and `utm_medium` in `cpc/paidsearch/ppc`)
- **retained_users**: Users active 3+ days in their first week (our retention definition)
- **user_activity**: Event-level data for cohort users in their first 7 days

---

## Query 1: Top Events by Campaign

**Purpose**: Understand what retained users are doing most, broken down by Google Ads campaign.

**Key Metrics**:
- Number of retained users performing each event
- Total event count
- Average events per user
- Percentage of total campaign activity

```sql
-- Top events for retained users by Google Ads campaign
WITH user_cohorts AS (
  SELECT 
    user_pseudo_id,
    traffic_source.source AS utm_source,
    traffic_source.medium AS utm_medium,
    traffic_source.name AS campaign_name,
    MIN(PARSE_DATE('%Y%m%d', event_date)) AS install_date
  FROM `yral-staging.analytics_XXXXX.events_*`  -- Replace XXXXX with your GA4 dataset ID
  WHERE 
    event_name = 'first_open'
    AND traffic_source.source = 'google'
    AND traffic_source.medium IN ('cpc', 'paidsearch', 'ppc')
    AND _TABLE_SUFFIX BETWEEN FORMAT_DATE('%Y%m%d', DATE_SUB(CURRENT_DATE(), INTERVAL 60 DAY))
                          AND FORMAT_DATE('%Y%m%d', CURRENT_DATE())
  GROUP BY 1, 2, 3, 4
),

-- Calculate user activity in first 7 days
user_activity AS (
  SELECT
    c.user_pseudo_id,
    c.campaign_name,
    c.install_date,
    e.event_name,
    COUNT(*) AS event_count,
    COUNT(DISTINCT PARSE_DATE('%Y%m%d', e.event_date)) AS active_days
  FROM user_cohorts c
  JOIN `yral-staging.analytics_XXXXX.events_*` e
    ON c.user_pseudo_id = e.user_pseudo_id
  WHERE 
    PARSE_DATE('%Y%m%d', e.event_date) BETWEEN c.install_date 
                                           AND DATE_ADD(c.install_date, INTERVAL 7 DAY)
    AND _TABLE_SUFFIX BETWEEN FORMAT_DATE('%Y%m%d', DATE_SUB(CURRENT_DATE(), INTERVAL 60 DAY))
                          AND FORMAT_DATE('%Y%m%d', CURRENT_DATE())
  GROUP BY 1, 2, 3, 4
),

-- Define retained users (active 3+ days in first week)
retained_users AS (
  SELECT 
    user_pseudo_id,
    campaign_name,
    MAX(active_days) AS total_active_days
  FROM user_activity
  GROUP BY 1, 2
  HAVING MAX(active_days) >= 3
)

-- Top events for retained users by campaign
SELECT 
  ua.campaign_name,
  ua.event_name,
  COUNT(DISTINCT ua.user_pseudo_id) AS retained_user_count,
  SUM(ua.event_count) AS total_events,
  ROUND(AVG(ua.event_count), 2) AS avg_events_per_user,
  ROUND(SUM(ua.event_count) * 100.0 / SUM(SUM(ua.event_count)) OVER (PARTITION BY ua.campaign_name), 2) AS pct_of_campaign_activity
FROM user_activity ua
JOIN retained_users r
  ON ua.user_pseudo_id = r.user_pseudo_id
  AND ua.campaign_name = r.campaign_name
GROUP BY 1, 2
ORDER BY 1, 6 DESC;
```

**Expected Output**:
| campaign_name | event_name | retained_user_count | total_events | avg_events_per_user | pct_of_campaign_activity |
|---------------|------------|---------------------|--------------|---------------------|--------------------------|
| Campaign A | video_viewed | 150 | 4500 | 30.00 | 45.2 |
| Campaign A | screen_view | 150 | 2000 | 13.33 | 20.1 |

---

## Query 2: Event Sequence Analysis

**Purpose**: Understand the first actions users take after install. Helps identify onboarding success patterns.

**Key Metrics**:
- First 5 events users perform
- How many users perform each event at each position
- Event sequence patterns

```sql
-- First 5 events after install for retained Google Ads users
WITH user_cohorts AS (
  SELECT 
    user_pseudo_id,
    traffic_source.name AS campaign_name,
    MIN(event_timestamp) AS install_timestamp
  FROM `yral-staging.analytics_XXXXX.events_*`
  WHERE 
    event_name = 'first_open'
    AND traffic_source.source = 'google'
    AND traffic_source.medium IN ('cpc', 'paidsearch', 'ppc')
    AND _TABLE_SUFFIX BETWEEN FORMAT_DATE('%Y%m%d', DATE_SUB(CURRENT_DATE(), INTERVAL 60 DAY))
                          AND FORMAT_DATE('%Y%m%d', CURRENT_DATE())
  GROUP BY 1, 2
),

user_activity AS (
  SELECT
    c.user_pseudo_id,
    c.campaign_name,
    e.event_name,
    e.event_timestamp,
    ROW_NUMBER() OVER (
      PARTITION BY c.user_pseudo_id 
      ORDER BY e.event_timestamp
    ) AS event_sequence_number
  FROM user_cohorts c
  JOIN `yral-staging.analytics_XXXXX.events_*` e
    ON c.user_pseudo_id = e.user_pseudo_id
  WHERE 
    e.event_timestamp >= c.install_timestamp
    AND e.event_timestamp <= TIMESTAMP_ADD(c.install_timestamp, INTERVAL 7 DAY)
    AND _TABLE_SUFFIX BETWEEN FORMAT_DATE('%Y%m%d', DATE_SUB(CURRENT_DATE(), INTERVAL 60 DAY))
                          AND FORMAT_DATE('%Y%m%d', CURRENT_DATE())
),

retained_users AS (
  SELECT 
    user_pseudo_id,
    COUNT(DISTINCT DATE(TIMESTAMP_MICROS(event_timestamp))) AS active_days
  FROM user_activity
  GROUP BY 1
  HAVING COUNT(DISTINCT DATE(TIMESTAMP_MICROS(event_timestamp))) >= 3
)

SELECT 
  ua.campaign_name,
  ua.event_sequence_number,
  ua.event_name,
  COUNT(DISTINCT ua.user_pseudo_id) AS user_count,
  ROUND(COUNT(DISTINCT ua.user_pseudo_id) * 100.0 / 
        COUNT(DISTINCT ua.user_pseudo_id) OVER (PARTITION BY ua.campaign_name, ua.event_sequence_number), 2) AS pct_users
FROM user_activity ua
JOIN retained_users r ON ua.user_pseudo_id = r.user_pseudo_id
WHERE ua.event_sequence_number <= 5  -- First 5 events
GROUP BY 1, 2, 3
ORDER BY 1, 2, 4 DESC;
```

**Expected Output**:
| campaign_name | event_sequence_number | event_name | user_count | pct_users |
|---------------|----------------------|------------|------------|-----------|
| Campaign A | 1 | first_open | 150 | 100.00 |
| Campaign A | 2 | screen_view | 145 | 96.67 |
| Campaign A | 3 | video_viewed | 140 | 93.33 |

---

## Query 3: Behavior Evolution (Day 1 vs Day 7)

**Purpose**: Compare what users do on their first day vs their 7th day. Shows engagement maturity.

**Key Metrics**:
- Event counts on Day 0 vs Day 7
- User counts performing events on each day
- Growth ratio showing behavior change

```sql
-- Daily behavior comparison: Day 1 vs Day 7 for retained users
WITH user_cohorts AS (
  SELECT 
    user_pseudo_id,
    traffic_source.name AS campaign_name,
    MIN(PARSE_DATE('%Y%m%d', event_date)) AS install_date
  FROM `yral-staging.analytics_XXXXX.events_*`
  WHERE 
    event_name = 'first_open'
    AND traffic_source.source = 'google'
    AND traffic_source.medium IN ('cpc', 'paidsearch', 'ppc')
    AND _TABLE_SUFFIX BETWEEN FORMAT_DATE('%Y%m%d', DATE_SUB(CURRENT_DATE(), INTERVAL 60 DAY))
                          AND FORMAT_DATE('%Y%m%d', CURRENT_DATE())
  GROUP BY 1, 2
),

retained_users AS (
  SELECT 
    c.user_pseudo_id,
    c.campaign_name,
    c.install_date
  FROM user_cohorts c
  JOIN `yral-staging.analytics_XXXXX.events_*` e
    ON c.user_pseudo_id = e.user_pseudo_id
  WHERE 
    PARSE_DATE('%Y%m%d', e.event_date) BETWEEN c.install_date 
                                           AND DATE_ADD(c.install_date, INTERVAL 7 DAY)
    AND _TABLE_SUFFIX BETWEEN FORMAT_DATE('%Y%m%d', DATE_SUB(CURRENT_DATE(), INTERVAL 60 DAY))
                          AND FORMAT_DATE('%Y%m%d', CURRENT_DATE())
  GROUP BY 1, 2, 3
  HAVING COUNT(DISTINCT PARSE_DATE('%Y%m%d', e.event_date)) >= 3
),

daily_events AS (
  SELECT
    r.campaign_name,
    DATE_DIFF(PARSE_DATE('%Y%m%d', e.event_date), r.install_date, DAY) AS days_since_install,
    e.event_name,
    COUNT(*) AS event_count,
    COUNT(DISTINCT r.user_pseudo_id) AS user_count
  FROM retained_users r
  JOIN `yral-staging.analytics_XXXXX.events_*` e
    ON r.user_pseudo_id = e.user_pseudo_id
  WHERE 
    PARSE_DATE('%Y%m%d', e.event_date) BETWEEN r.install_date 
                                           AND DATE_ADD(r.install_date, INTERVAL 7 DAY)
    AND _TABLE_SUFFIX BETWEEN FORMAT_DATE('%Y%m%d', DATE_SUB(CURRENT_DATE(), INTERVAL 60 DAY))
                          AND FORMAT_DATE('%Y%m%d', CURRENT_DATE())
  GROUP BY 1, 2, 3
)

SELECT 
  campaign_name,
  event_name,
  SUM(CASE WHEN days_since_install = 0 THEN event_count ELSE 0 END) AS day_0_events,
  SUM(CASE WHEN days_since_install = 0 THEN user_count ELSE 0 END) AS day_0_users,
  SUM(CASE WHEN days_since_install = 7 THEN event_count ELSE 0 END) AS day_7_events,
  SUM(CASE WHEN days_since_install = 7 THEN user_count ELSE 0 END) AS day_7_users,
  ROUND(SAFE_DIVIDE(
    SUM(CASE WHEN days_since_install = 7 THEN event_count ELSE 0 END),
    SUM(CASE WHEN days_since_install = 0 THEN event_count ELSE 0 END)
  ), 2) AS event_growth_ratio
FROM daily_events
GROUP BY 1, 2
HAVING day_0_events > 0 OR day_7_events > 0
ORDER BY 1, day_7_events DESC;
```

**Expected Output**:
| campaign_name | event_name | day_0_events | day_0_users | day_7_events | day_7_users | event_growth_ratio |
|---------------|------------|--------------|-------------|--------------|-------------|-------------------|
| Campaign A | video_viewed | 500 | 150 | 450 | 120 | 0.90 |
| Campaign A | tournament_voted | 50 | 20 | 200 | 80 | 4.00 |

**Interpretation**:
- `event_growth_ratio > 1.0`: Users are doing MORE of this activity by Day 7 (habit forming)
- `event_growth_ratio < 1.0`: Activity decreases over time (novelty effect)

---

## Query 4: Power User Behaviors

**Purpose**: Identify behaviors of top 20% most active retained users (power users).

**Key Metrics**:
- Events performed by power users vs others
- Engagement quintiles
- Average events per power user

```sql
-- Identify power user behaviors (top 20% most active retained users)
WITH user_cohorts AS (
  SELECT 
    user_pseudo_id,
    traffic_source.name AS campaign_name,
    MIN(PARSE_DATE('%Y%m%d', event_date)) AS install_date
  FROM `yral-staging.analytics_XXXXX.events_*`
  WHERE 
    event_name = 'first_open'
    AND traffic_source.source = 'google'
    AND traffic_source.medium IN ('cpc', 'paidsearch', 'ppc')
    AND _TABLE_SUFFIX BETWEEN FORMAT_DATE('%Y%m%d', DATE_SUB(CURRENT_DATE(), INTERVAL 60 DAY))
                          AND FORMAT_DATE('%Y%m%d', CURRENT_DATE())
  GROUP BY 1, 2
),

user_engagement AS (
  SELECT
    c.user_pseudo_id,
    c.campaign_name,
    COUNT(*) AS total_events,
    COUNT(DISTINCT PARSE_DATE('%Y%m%d', e.event_date)) AS active_days
  FROM user_cohorts c
  JOIN `yral-staging.analytics_XXXXX.events_*` e
    ON c.user_pseudo_id = e.user_pseudo_id
  WHERE 
    PARSE_DATE('%Y%m%d', e.event_date) BETWEEN c.install_date 
                                           AND DATE_ADD(c.install_date, INTERVAL 7 DAY)
    AND _TABLE_SUFFIX BETWEEN FORMAT_DATE('%Y%m%d', DATE_SUB(CURRENT_DATE(), INTERVAL 60 DAY))
                          AND FORMAT_DATE('%Y%m%d', CURRENT_DATE())
  GROUP BY 1, 2
  HAVING COUNT(DISTINCT PARSE_DATE('%Y%m%d', e.event_date)) >= 3
),

power_users AS (
  SELECT
    user_pseudo_id,
    campaign_name,
    total_events,
    NTILE(5) OVER (PARTITION BY campaign_name ORDER BY total_events DESC) AS engagement_quintile
  FROM user_engagement
)

SELECT 
  p.campaign_name,
  p.engagement_quintile,
  e.event_name,
  COUNT(DISTINCT p.user_pseudo_id) AS user_count,
  SUM(CAST(e.event_value AS INT64)) AS total_event_value,
  COUNT(*) AS event_count,
  ROUND(AVG(COUNT(*)) OVER (PARTITION BY p.campaign_name, p.engagement_quintile), 2) AS avg_events_per_user
FROM power_users p
JOIN `yral-staging.analytics_XXXXX.events_*` e
  ON p.user_pseudo_id = e.user_pseudo_id
WHERE 
  p.engagement_quintile = 1  -- Top 20% (change to 2-5 for other quintiles)
  AND _TABLE_SUFFIX BETWEEN FORMAT_DATE('%Y%m%d', DATE_SUB(CURRENT_DATE(), INTERVAL 60 DAY))
                        AND FORMAT_DATE('%Y%m%d', CURRENT_DATE())
GROUP BY 1, 2, 3
ORDER BY 1, 2, 6 DESC
LIMIT 100;
```

**Tip**: Change `engagement_quintile = 1` to compare quintiles (1=top 20%, 5=bottom 20%).

---

## Query 5: Session-Level Engagement

**Purpose**: Analyze session depth and event diversity for retained users.

**Key Metrics**:
- Average events per session
- Average unique events per session (diversity)
- Total sessions and users by campaign

```sql
-- Average session depth and event diversity for retained users
WITH user_cohorts AS (
  SELECT 
    user_pseudo_id,
    traffic_source.name AS campaign_name,
    MIN(PARSE_DATE('%Y%m%d', event_date)) AS install_date
  FROM `yral-staging.analytics_XXXXX.events_*`
  WHERE 
    event_name = 'first_open'
    AND traffic_source.source = 'google'
    AND traffic_source.medium IN ('cpc', 'paidsearch', 'ppc')
    AND _TABLE_SUFFIX BETWEEN FORMAT_DATE('%Y%m%d', DATE_SUB(CURRENT_DATE(), INTERVAL 60 DAY))
                          AND FORMAT_DATE('%Y%m%d', CURRENT_DATE())
  GROUP BY 1, 2
),

retained_users AS (
  SELECT 
    c.user_pseudo_id,
    c.campaign_name
  FROM user_cohorts c
  JOIN `yral-staging.analytics_XXXXX.events_*` e
    ON c.user_pseudo_id = e.user_pseudo_id
  WHERE 
    PARSE_DATE('%Y%m%d', e.event_date) BETWEEN c.install_date 
                                           AND DATE_ADD(c.install_date, INTERVAL 7 DAY)
    AND _TABLE_SUFFIX BETWEEN FORMAT_DATE('%Y%m%d', DATE_SUB(CURRENT_DATE(), INTERVAL 60 DAY))
                          AND FORMAT_DATE('%Y%m%d', CURRENT_DATE())
  GROUP BY 1, 2
  HAVING COUNT(DISTINCT PARSE_DATE('%Y%m%d', e.event_date)) >= 3
),

session_behavior AS (
  SELECT
    r.campaign_name,
    e.user_pseudo_id,
    (SELECT value.int_value FROM UNNEST(e.event_params) WHERE key = 'ga_session_id') AS session_id,
    COUNT(*) AS events_per_session,
    COUNT(DISTINCT e.event_name) AS unique_events_per_session
  FROM retained_users r
  JOIN `yral-staging.analytics_XXXXX.events_*` e
    ON r.user_pseudo_id = e.user_pseudo_id
  WHERE 
    _TABLE_SUFFIX BETWEEN FORMAT_DATE('%Y%m%d', DATE_SUB(CURRENT_DATE(), INTERVAL 60 DAY))
                      AND FORMAT_DATE('%Y%m%d', CURRENT_DATE())
  GROUP BY 1, 2, 3
)

SELECT 
  campaign_name,
  ROUND(AVG(events_per_session), 2) AS avg_events_per_session,
  ROUND(AVG(unique_events_per_session), 2) AS avg_unique_events_per_session,
  ROUND(STDDEV(events_per_session), 2) AS stddev_events_per_session,
  COUNT(DISTINCT session_id) AS total_sessions,
  COUNT(DISTINCT user_pseudo_id) AS total_users
FROM session_behavior
GROUP BY 1
ORDER BY 2 DESC;
```

**Expected Output**:
| campaign_name | avg_events_per_session | avg_unique_events_per_session | stddev_events_per_session | total_sessions | total_users |
|---------------|------------------------|-------------------------------|---------------------------|----------------|-------------|
| Campaign A | 12.5 | 5.8 | 8.3 | 800 | 150 |

**Interpretation**:
- Higher `avg_unique_events_per_session` = users exploring more features
- Higher `avg_events_per_session` = deeper engagement per session

---

## Query 6: Video Engagement Deep Dive

**Purpose**: YRAL-specific analysis of video viewing patterns for retained users.

**Key Metrics**:
- Video views, votes, shares per campaign
- Average watch time
- Vote rate (votes/views ratio)
- Videos per user

```sql
-- Video viewing patterns for retained users
WITH user_cohorts AS (
  SELECT 
    user_pseudo_id,
    traffic_source.name AS campaign_name,
    MIN(PARSE_DATE('%Y%m%d', event_date)) AS install_date
  FROM `yral-staging.analytics_XXXXX.events_*`
  WHERE 
    event_name = 'first_open'
    AND traffic_source.source = 'google'
    AND traffic_source.medium IN ('cpc', 'paidsearch', 'ppc')
    AND _TABLE_SUFFIX BETWEEN FORMAT_DATE('%Y%m%d', DATE_SUB(CURRENT_DATE(), INTERVAL 60 DAY))
                          AND FORMAT_DATE('%Y%m%d', CURRENT_DATE())
  GROUP BY 1, 2
),

retained_users AS (
  SELECT 
    c.user_pseudo_id,
    c.campaign_name
  FROM user_cohorts c
  JOIN `yral-staging.analytics_XXXXX.events_*` e
    ON c.user_pseudo_id = e.user_pseudo_id
  WHERE 
    PARSE_DATE('%Y%m%d', e.event_date) BETWEEN c.install_date 
                                           AND DATE_ADD(c.install_date, INTERVAL 7 DAY)
    AND _TABLE_SUFFIX BETWEEN FORMAT_DATE('%Y%m%d', DATE_SUB(CURRENT_DATE(), INTERVAL 60 DAY))
                          AND FORMAT_DATE('%Y%m%d', CURRENT_DATE())
  GROUP BY 1, 2
  HAVING COUNT(DISTINCT PARSE_DATE('%Y%m%d', e.event_date)) >= 3
)

SELECT 
  r.campaign_name,
  COUNT(DISTINCT r.user_pseudo_id) AS retained_users,
  COUNTIF(e.event_name = 'video_viewed') AS video_views,
  ROUND(AVG(CASE WHEN e.event_name = 'video_viewed' 
                 THEN (SELECT value.int_value FROM UNNEST(e.event_params) WHERE key = 'watch_time_ms') 
                 END), 0) AS avg_watch_time_ms,
  COUNTIF(e.event_name = 'video_voted') AS video_votes,
  COUNTIF(e.event_name = 'video_shared') AS video_shares,
  COUNTIF(e.event_name = 'user_followed') AS follows,
  ROUND(COUNTIF(e.event_name = 'video_viewed') * 1.0 / COUNT(DISTINCT r.user_pseudo_id), 2) AS videos_per_user,
  ROUND(COUNTIF(e.event_name = 'video_voted') * 1.0 / COUNTIF(e.event_name = 'video_viewed') * 100, 2) AS vote_rate_pct
FROM retained_users r
JOIN `yral-staging.analytics_XXXXX.events_*` e
  ON r.user_pseudo_id = e.user_pseudo_id
WHERE 
  _TABLE_SUFFIX BETWEEN FORMAT_DATE('%Y%m%d', DATE_SUB(CURRENT_DATE(), INTERVAL 60 DAY))
                    AND FORMAT_DATE('%Y%m%d', CURRENT_DATE())
GROUP BY 1
ORDER BY 2 DESC;
```

**Expected Output**:
| campaign_name | retained_users | video_views | avg_watch_time_ms | video_votes | video_shares | follows | videos_per_user | vote_rate_pct |
|---------------|----------------|-------------|-------------------|-------------|--------------|---------|-----------------|---------------|
| Campaign A | 150 | 4500 | 15000 | 900 | 50 | 75 | 30.00 | 20.00 |

**YRAL-Specific Notes**:
- Replace `watch_time_ms` with actual event parameter name if different
- Add `video_uploaded`, `comment_posted` events if tracked

---

## Query 7: Tournament & Game Engagement

**Purpose**: Understand tournament and game participation for retained users.

**Key Metrics**:
- Tournament registration and voting rates
- Game play frequency
- Average votes per tournament

```sql
-- Tournament and game participation for retained users
WITH user_cohorts AS (
  SELECT 
    user_pseudo_id,
    traffic_source.name AS campaign_name,
    MIN(PARSE_DATE('%Y%m%d', event_date)) AS install_date
  FROM `yral-staging.analytics_XXXXX.events_*`
  WHERE 
    event_name = 'first_open'
    AND traffic_source.source = 'google'
    AND traffic_source.medium IN ('cpc', 'paidsearch', 'ppc')
    AND _TABLE_SUFFIX BETWEEN FORMAT_DATE('%Y%m%d', DATE_SUB(CURRENT_DATE(), INTERVAL 60 DAY))
                          AND FORMAT_DATE('%Y%m%d', CURRENT_DATE())
  GROUP BY 1, 2
),

retained_users AS (
  SELECT 
    c.user_pseudo_id,
    c.campaign_name
  FROM user_cohorts c
  JOIN `yral-staging.analytics_XXXXX.events_*` e
    ON c.user_pseudo_id = e.user_pseudo_id
  WHERE 
    PARSE_DATE('%Y%m%d', e.event_date) BETWEEN c.install_date 
                                           AND DATE_ADD(c.install_date, INTERVAL 7 DAY)
    AND _TABLE_SUFFIX BETWEEN FORMAT_DATE('%Y%m%d', DATE_SUB(CURRENT_DATE(), INTERVAL 60 DAY))
                          AND FORMAT_DATE('%Y%m%d', CURRENT_DATE())
  GROUP BY 1, 2
  HAVING COUNT(DISTINCT PARSE_DATE('%Y%m%d', e.event_date)) >= 3
)

SELECT 
  r.campaign_name,
  COUNT(DISTINCT r.user_pseudo_id) AS total_retained_users,
  COUNTIF(e.event_name = 'tournament_registered') AS tournament_registrations,
  COUNTIF(e.event_name = 'tournament_voted') AS tournament_votes,
  COUNTIF(e.event_name = 'game_played') AS game_plays,
  ROUND(COUNTIF(e.event_name = 'tournament_registered') * 100.0 / COUNT(DISTINCT r.user_pseudo_id), 2) AS tournament_participation_rate,
  ROUND(COUNTIF(e.event_name = 'game_played') * 100.0 / COUNT(DISTINCT r.user_pseudo_id), 2) AS game_participation_rate,
  ROUND(AVG(CASE WHEN e.event_name = 'tournament_voted' 
                 THEN (SELECT value.int_value FROM UNNEST(e.event_params) WHERE key = 'votes_cast') 
                 END), 2) AS avg_votes_per_tournament
FROM retained_users r
JOIN `yral-staging.analytics_XXXXX.events_*` e
  ON r.user_pseudo_id = e.user_pseudo_id
WHERE 
  _TABLE_SUFFIX BETWEEN FORMAT_DATE('%Y%m%d', DATE_SUB(CURRENT_DATE(), INTERVAL 60 DAY))
                    AND FORMAT_DATE('%Y%m%d', CURRENT_DATE())
GROUP BY 1
ORDER BY 2 DESC;
```

**Expected Output**:
| campaign_name | total_retained_users | tournament_registrations | tournament_votes | game_plays | tournament_participation_rate | game_participation_rate | avg_votes_per_tournament |
|---------------|----------------------|--------------------------|------------------|------------|-------------------------------|-------------------------|--------------------------|
| Campaign A | 150 | 75 | 300 | 200 | 50.00 | 66.67 | 4.00 |

---

## Query 8: Retained vs Churned User Comparison

**Purpose**: Compare behavior between users who retained vs those who churned.

**Key Metrics**:
- Event counts for retained vs churned cohorts
- Identify differentiating behaviors

```sql
-- Compare retained vs churned user behaviors
WITH user_cohorts AS (
  SELECT 
    user_pseudo_id,
    traffic_source.name AS campaign_name,
    MIN(PARSE_DATE('%Y%m%d', event_date)) AS install_date
  FROM `yral-staging.analytics_XXXXX.events_*`
  WHERE 
    event_name = 'first_open'
    AND traffic_source.source = 'google'
    AND traffic_source.medium IN ('cpc', 'paidsearch', 'ppc')
    AND _TABLE_SUFFIX BETWEEN FORMAT_DATE('%Y%m%d', DATE_SUB(CURRENT_DATE(), INTERVAL 60 DAY))
                          AND FORMAT_DATE('%Y%m%d', CURRENT_DATE())
  GROUP BY 1, 2
),

user_classification AS (
  SELECT
    c.user_pseudo_id,
    c.campaign_name,
    c.install_date,
    COUNT(DISTINCT PARSE_DATE('%Y%m%d', e.event_date)) AS active_days,
    CASE 
      WHEN COUNT(DISTINCT PARSE_DATE('%Y%m%d', e.event_date)) >= 3 THEN 'Retained'
      ELSE 'Churned'
    END AS user_type
  FROM user_cohorts c
  JOIN `yral-staging.analytics_XXXXX.events_*` e
    ON c.user_pseudo_id = e.user_pseudo_id
  WHERE 
    PARSE_DATE('%Y%m%d', e.event_date) BETWEEN c.install_date 
                                           AND DATE_ADD(c.install_date, INTERVAL 7 DAY)
    AND _TABLE_SUFFIX BETWEEN FORMAT_DATE('%Y%m%d', DATE_SUB(CURRENT_DATE(), INTERVAL 60 DAY))
                          AND FORMAT_DATE('%Y%m%d', CURRENT_DATE())
  GROUP BY 1, 2, 3
),

event_counts AS (
  SELECT
    uc.campaign_name,
    uc.user_type,
    e.event_name,
    COUNT(DISTINCT uc.user_pseudo_id) AS user_count,
    COUNT(*) AS event_count
  FROM user_classification uc
  JOIN `yral-staging.analytics_XXXXX.events_*` e
    ON uc.user_pseudo_id = e.user_pseudo_id
  WHERE 
    PARSE_DATE('%Y%m%d', e.event_date) BETWEEN uc.install_date 
                                           AND DATE_ADD(uc.install_date, INTERVAL 7 DAY)
    AND _TABLE_SUFFIX BETWEEN FORMAT_DATE('%Y%m%d', DATE_SUB(CURRENT_DATE(), INTERVAL 60 DAY))
                          AND FORMAT_DATE('%Y%m%d', CURRENT_DATE())
  GROUP BY 1, 2, 3
)

SELECT 
  campaign_name,
  event_name,
  MAX(CASE WHEN user_type = 'Retained' THEN user_count END) AS retained_user_count,
  MAX(CASE WHEN user_type = 'Retained' THEN event_count END) AS retained_event_count,
  MAX(CASE WHEN user_type = 'Churned' THEN user_count END) AS churned_user_count,
  MAX(CASE WHEN user_type = 'Churned' THEN event_count END) AS churned_event_count,
  ROUND(MAX(CASE WHEN user_type = 'Retained' THEN event_count END) * 1.0 / 
        NULLIF(MAX(CASE WHEN user_type = 'Retained' THEN user_count END), 0), 2) AS retained_events_per_user,
  ROUND(MAX(CASE WHEN user_type = 'Churned' THEN event_count END) * 1.0 / 
        NULLIF(MAX(CASE WHEN user_type = 'Churned' THEN user_count END), 0), 2) AS churned_events_per_user,
  ROUND((MAX(CASE WHEN user_type = 'Retained' THEN event_count END) * 1.0 / 
         NULLIF(MAX(CASE WHEN user_type = 'Retained' THEN user_count END), 0)) - 
        (MAX(CASE WHEN user_type = 'Churned' THEN event_count END) * 1.0 / 
         NULLIF(MAX(CASE WHEN user_type = 'Churned' THEN user_count END), 0)), 2) AS event_diff
FROM event_counts
GROUP BY 1, 2
HAVING retained_user_count > 0 OR churned_user_count > 0
ORDER BY 1, ABS(event_diff) DESC;
```

**Expected Output**:
| campaign_name | event_name | retained_user_count | retained_event_count | churned_user_count | churned_event_count | retained_events_per_user | churned_events_per_user | event_diff |
|---------------|------------|---------------------|----------------------|--------------------|---------------------|--------------------------|-------------------------|------------|
| Campaign A | tournament_voted | 120 | 600 | 30 | 30 | 5.00 | 1.00 | 4.00 |

**Interpretation**:
- Positive `event_diff`: Retained users do this MORE (retention driver)
- Negative `event_diff`: Churned users did this more (potential red flag)

---

## Query 9: Feature Adoption Timeline

**Purpose**: When do users first try each feature? Helps identify critical adoption windows.

```sql
-- Time to first feature adoption for retained users
WITH user_cohorts AS (
  SELECT 
    user_pseudo_id,
    traffic_source.name AS campaign_name,
    MIN(event_timestamp) AS install_timestamp,
    MIN(PARSE_DATE('%Y%m%d', event_date)) AS install_date
  FROM `yral-staging.analytics_XXXXX.events_*`
  WHERE 
    event_name = 'first_open'
    AND traffic_source.source = 'google'
    AND traffic_source.medium IN ('cpc', 'paidsearch', 'ppc')
    AND _TABLE_SUFFIX BETWEEN FORMAT_DATE('%Y%m%d', DATE_SUB(CURRENT_DATE(), INTERVAL 60 DAY))
                          AND FORMAT_DATE('%Y%m%d', CURRENT_DATE())
  GROUP BY 1, 2
),

retained_users AS (
  SELECT 
    c.user_pseudo_id,
    c.campaign_name,
    c.install_timestamp
  FROM user_cohorts c
  JOIN `yral-staging.analytics_XXXXX.events_*` e
    ON c.user_pseudo_id = e.user_pseudo_id
  WHERE 
    PARSE_DATE('%Y%m%d', e.event_date) BETWEEN c.install_date 
                                           AND DATE_ADD(c.install_date, INTERVAL 7 DAY)
    AND _TABLE_SUFFIX BETWEEN FORMAT_DATE('%Y%m%d', DATE_SUB(CURRENT_DATE(), INTERVAL 60 DAY))
                          AND FORMAT_DATE('%Y%m%d', CURRENT_DATE())
  GROUP BY 1, 2, 3
  HAVING COUNT(DISTINCT PARSE_DATE('%Y%m%d', e.event_date)) >= 3
),

first_feature_use AS (
  SELECT
    r.campaign_name,
    r.user_pseudo_id,
    e.event_name,
    MIN(e.event_timestamp) AS first_event_timestamp,
    r.install_timestamp
  FROM retained_users r
  JOIN `yral-staging.analytics_XXXXX.events_*` e
    ON r.user_pseudo_id = e.user_pseudo_id
  WHERE 
    e.event_name IN (
      'video_viewed', 
      'tournament_registered', 
      'game_played', 
      'upload_video_clicked',
      'user_followed',
      'wallet_viewed'
    )
    AND _TABLE_SUFFIX BETWEEN FORMAT_DATE('%Y%m%d', DATE_SUB(CURRENT_DATE(), INTERVAL 60 DAY))
                          AND FORMAT_DATE('%Y%m%d', CURRENT_DATE())
  GROUP BY 1, 2, 3, 5
)

SELECT 
  campaign_name,
  event_name,
  COUNT(DISTINCT user_pseudo_id) AS users_who_tried,
  ROUND(AVG(TIMESTAMP_DIFF(first_event_timestamp, install_timestamp, HOUR)), 2) AS avg_hours_to_first_use,
  ROUND(PERCENTILE_CONT(TIMESTAMP_DIFF(first_event_timestamp, install_timestamp, HOUR), 0.5) OVER (PARTITION BY campaign_name, event_name), 2) AS median_hours_to_first_use,
  ROUND(COUNT(DISTINCT user_pseudo_id) * 100.0 / 
        COUNT(DISTINCT user_pseudo_id) OVER (PARTITION BY campaign_name), 2) AS adoption_rate_pct
FROM first_feature_use
GROUP BY 1, 2
ORDER BY 1, 6 DESC;
```

**Expected Output**:
| campaign_name | event_name | users_who_tried | avg_hours_to_first_use | median_hours_to_first_use | adoption_rate_pct |
|---------------|------------|-----------------|------------------------|---------------------------|-------------------|
| Campaign A | video_viewed | 150 | 0.5 | 0.2 | 100.00 |
| Campaign A | tournament_registered | 75 | 12.3 | 8.5 | 50.00 |

---

## How to Run

### Option 1: BigQuery Console (Recommended)

1. Go to https://console.cloud.google.com/bigquery?project=yral-staging
2. Click **"+ Compose new query"**
3. Find your dataset ID:
   - Look in the Explorer panel on the left
   - Expand `yral-staging` → find `analytics_XXXXXXXXX`
4. Copy a query from above
5. Replace `analytics_XXXXX` with your actual dataset name (e.g., `analytics_123456789`)
6. Click **"Run"**

### Option 2: bq Command Line

```bash
# First, find your dataset
bq ls --project_id=yral-staging

# Run a query (example)
bq query --project_id=yral-staging --use_legacy_sql=false '
SELECT * FROM `yral-staging.analytics_XXXXX.events_*` 
WHERE event_name = "first_open" 
LIMIT 10
'
```

### Option 3: Save as BigQuery View

To create reusable views:

```sql
CREATE OR REPLACE VIEW `yral-staging.analytics_XXXXX.retained_user_top_events` AS
-- Paste Query 1 here
```

---

## Query Customization

### Adjust Retention Definition

Change this line in the `retained_users` CTE:

```sql
HAVING COUNT(DISTINCT PARSE_DATE('%Y%m%d', e.event_date)) >= 3  -- Change 3 to your threshold
```

### Adjust Time Window

Change the lookback period (currently 60 days):

```sql
AND _TABLE_SUFFIX BETWEEN FORMAT_DATE('%Y%m%d', DATE_SUB(CURRENT_DATE(), INTERVAL 60 DAY))
                      AND FORMAT_DATE('%Y%m%d', CURRENT_DATE())
```

### Filter by Specific Campaign

Add to the `user_cohorts` CTE:

```sql
AND traffic_source.name = 'Your Campaign Name'
```

### Add Event Parameters

Extract custom event parameters:

```sql
(SELECT value.string_value FROM UNNEST(e.event_params) WHERE key = 'your_param_name') AS your_param
```

---

## Performance Tips

1. **Use table wildcards efficiently**: The `_TABLE_SUFFIX` filter reduces scanned data
2. **Limit date ranges**: Shorter date ranges = faster queries and lower cost
3. **Add LIMIT clauses**: For exploratory queries, add `LIMIT 1000` to avoid huge result sets
4. **Partition filtering**: GA4 tables are partitioned by date, so date filters are critical
5. **Use query validator**: BigQuery shows estimated bytes scanned before running

---

## Troubleshooting

### Empty Results

**Issue**: Query returns no rows

**Solutions**:
- Verify GA4 export is working: `SELECT COUNT(*) FROM 'yral-staging.analytics_XXXXX.events_*' LIMIT 1`
- Check if Google Ads users exist: Run just the `user_cohorts` CTE to see if any users match
- Verify UTM parameters are being tracked in Firebase
- Check date range - you may need more historical data

### Column Not Found Errors

**Issue**: `Unrecognized name: event_value` or similar

**Solutions**:
- Check your GA4 schema: `SELECT * FROM 'yral-staging.analytics_XXXXX.events_*' LIMIT 1`
- GA4 event parameters are in the `event_params` array, not top-level columns
- Use `(SELECT value.int_value FROM UNNEST(event_params) WHERE key = 'param_name')` to extract

### Quota Exceeded

**Issue**: `Query exceeded resource limits`

**Solutions**:
- Reduce date range in `_TABLE_SUFFIX` filter
- Add more specific `WHERE` filters
- Use `LIMIT` clauses
- Consider creating intermediate tables/views

---

## Next Steps

After running these queries, you can:

1. **Identify retention drivers**: Look for events with high `event_diff` in Query 8
2. **Optimize campaigns**: Focus on campaigns with highest retained user engagement
3. **Improve onboarding**: Use Query 2 to understand critical first events
4. **Feature prioritization**: Events with high adoption rates (Query 9) are working well
5. **Power user analysis**: Use Query 4 to understand what makes users highly engaged

---

## Related Documentation

- [Firebase BigQuery Export Schema](https://support.google.com/firebase/answer/7029846)
- [GA4 BigQuery Export Reference](https://support.google.com/analytics/answer/9358801)
- [BigQuery Standard SQL Reference](https://cloud.google.com/bigquery/docs/reference/standard-sql/query-syntax)

---

**Document Version**: 1.0  
**Last Updated**: 2026-02-12  
**Project**: YRAL Mobile - Google Ads Attribution Analysis
