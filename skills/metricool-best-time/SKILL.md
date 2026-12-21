---
name: metricool-best-time
description: The best days and hours to post on each of the user's networks, from Metricool. Shows the top three slots per network in the brand's time zone and offers to schedule a post in the top one. Use when the user asks "when should I post", "best time to post", "what time works best on Instagram", "which day gets more reach", or wants a weekly posting schedule. Not for analytics reports, competitors or writing posts.
---

# Metricool best time

Give the user the top three slots per network, in one block, one line per network, and offer to schedule a post in the best one. Only share times Metricool returned. Never claim a slot comes from this account's own audience unless you know it does.

Reply in the user's language. Never say "tool", "connector" or "API" to the user: say "Metricool". Every time is in the brand's time zone, the one in its settings, not the user's locale and not yours.

## 1. Check the connection and resolve the brand

- Call `getBrandSettings`. On an authentication error, tell the user to reconnect Metricool from their assistant's connector settings and retry after they confirm. Never ask for passwords, API keys or tokens in the chat.
- If the request names a brand, use it. If there are several and the request does not say which, ask before reading anything. Do not pick the first one.

## 2. Read the best times

Best times exist for Instagram, Facebook, X, LinkedIn, YouTube and TikTok. For each of those connected to the brand, call `getBestTimeToPostByNetwork` with the brand id, the network, the coming week as the range and the brand's time zone.

The answer is a grid of day of the week (1 to 7, Monday first) and hour, each with a weight. Read it by day and hour, not by row order: Metricool does not always return it sorted. Three shapes come back:

- Weights with clear peaks: the top three slots.
- Ones and zeros with no peak (X does this): say Metricool marks most of the day as fine and give the network default below.
- All zeros, or an empty reply: no data yet. Best times can take up to a week to appear after connecting.

Metricool does not say whether the slots come from this account's audience or from general activity patterns on the network. Present them as "a good time for most accounts on {network}", never as the account's own audience, unless you know the account qualifies (Instagram connected through a Facebook Page, TikTok business accounts, X with at least 300 active followers).

Networks without best-time data (Threads, Bluesky, Pinterest, Google Business Profile) and networks with no data yet get a default, said as a default that will improve once Metricool has a week of data: Instagram 19:00 to 21:00 any day. TikTok 18:00 to 21:00. LinkedIn Tuesday to Thursday 9:00 to 12:00. Any other network Tuesday to Thursday 15:00 to 20:00.

## 3. Show it

One block, one line per network, no explanation of how best times are calculated unless they ask.

Say: "Best times for **{brand}**, in {time zone}.

- **{network}**: {slot}, {slot} and {slot}. A good time for most accounts on this network.
- **{network without data}**: {default slot}, a general default until Metricool has a week of your data."

## 4. Next step

Offer one next action, not a list: "Want me to schedule a post in the top slot of {network}?" On a yes, hand off to the publishing flow with the slot already decided, so it skips its own time step.

## Out of scope here

Analytics reports have their own skill. Comments and messages, SmartLinks and deleting a post live in the Metricool web app: say so in one line and send the user there. Competitor comparisons are not covered yet: say so in one line.

## Hand-offs

- Write and schedule a post: metricool-get-started
- How the accounts are doing, any report: metricool-insights
- Compare with a competitor: not covered yet, say so in one line
