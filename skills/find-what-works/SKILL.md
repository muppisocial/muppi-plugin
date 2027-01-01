---
name: find-what-works
description: "Use when the person asks why numbers went up or down, what works best, or what to post more of."
---

# Find out what works
1. Read `get_stats` for at least 30 days and the period before. Use `get_network_overview` when one network is the question. When the person names the numbers they want, call `get_analytics_data_by_metrics` with only these; `get_analytics_available_metrics` gives the ids.
2. Compare like with like: format with format, day with day. Few posts mean a weak signal; say so.
3. Look at the three best and three weakest posts with `get_post_days` and name what differs: topic, first line, format, hour.
4. Answer in this order: what happened, the most likely reason and how sure you are, and what to do this week.

## Always
- Work from the real numbers and posts the tools return. When something is missing, say so; never fill a gap with a guess.
- Show the person what will go out (text, networks, time) and wait for a clear yes before anything is published, scheduled, sent, deleted or turned on.
- With more than one brand, ask which one. Never mix the data of two brands.
- Say times in the person's own time zone.
