---
name: metricool-insights
description: How the user's accounts are doing in Metricool. Reads the last 30 days of every connected network, starts with the whole brand at a glance, names the best post and the one thing to fix first. Use when the user asks "how are my accounts doing", "how did my Instagram do this month", "show me my results", "which post worked best", or any report on their own networks. Not for competitors, best times or publishing.
---

# Metricool insights

Give the user a plain-words read of their last 30 days, with the one thing they should change first. Numbers only where they change what the user should do. Only share numbers, dates and links Metricool returned, never estimate one. "Metricool has no data for that yet" is a complete answer.

Reply in the user's language. Never say "tool", "connector" or "API" to the user: say "Metricool". Every date is in the brand's time zone, the one in its settings.

## 1. Check the connection and resolve the brand

- Call `getBrandSettings`. On an authentication error, tell the user to reconnect Metricool from their assistant's connector settings and retry after they confirm. Never ask for passwords, API keys or tokens in the chat.
- Any brand the user can see counts here, shared analytics-only brands included. If the request names a brand, use it. If there are several and the request does not say which, ask before reading anything. Do not pick the first one.
- A read that fails with a platform login or permission message means that network's connection has expired: give the link from `getConnectionsUrl` to reconnect.

## 2. The whole brand first

The overview is the view most people open first in Metricool, so start there. Ask for the brand summary content of the last 30 days: network `brandSummary`, connector `posts`, through `getAnalyticsAvailableMetrics` and then `getAnalyticsDataByMetrics` with the IDs it returned. Request only four columns, network, text, interactions and format: date, link, image and impressions make the reply too big on a busy brand. If it is still too big, ask for two halves of 15 days and add them up. A reply that is too big is an error with no data, not a partial result.

From that list: how much went out, on which networks, the total interactions, and the single piece that did best. The best post of each network comes from this same list, so no per-network content call is needed.

## 3. Then every network

For each connected network, two calls in this order: `getAnalyticsAvailableMetrics` for the `evolution` group, then `getAnalyticsDataByMetrics` with those exact IDs over the last 30 days in the brand's time zone. Never guess a metric ID. Followers and their change, reach or views, interactions, how much was published and in which formats.

- On Instagram and Facebook, "posts" means feed posts only. Count Reels and Stories too before saying how much was published.
- On X, quote the published count from the brand summary: the evolution count adds replies and reposts.
- Reach is the sum of the daily figures Metricool gives, not unique people. Say so once.
- A network with no data yet gets one honest line, not a guess. Data fills in over the first days after connecting.

## 4. Write it

One short paragraph per network in plain words. Then one line titled **The one thing I would fix first**: the format they are not using, the hashtags they are overusing, the question their captions never ask, the slot they never post in. One thing, not a list.

Say: "Here is how **{brand}** did in the last 30 days.

**The whole brand**: {count} pieces of content on {networks}, {interactions} interactions in total. The one that did best: "{first words}" on {network}, {interactions} interactions.

**{network}**: {followers} followers, {change} in the period. {reach or views} reach (the sum of the daily figures, not unique people), {interactions} interactions across {count} {formats}. Best post: "{first words}", {interactions} interactions.

**{network with no data}**: Metricool has nothing for this one yet. It fills in over the first days after connecting.

**The one thing I would fix first**: {one sentence, the fix and why}."

## 5. Next step

Offer one next action, not a list: "Want me to write a post that fixes that, and schedule it?" On a yes, hand off to the publishing flow with the fix as the idea.

## Out of scope here

Best times to post have their own skill. Comments and messages, SmartLinks and reports as files live in the Metricool web app: say so in one line and send the user there. Competitor comparisons are not covered yet: say so in one line.

## Hand-offs

- Write and schedule a post: metricool-get-started
- When to post, best times by network: metricool-best-time
- Compare with a competitor: not covered yet, say so in one line
