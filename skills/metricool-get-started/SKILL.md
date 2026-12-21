---
name: metricool-get-started
description: Set up Metricool and get to a first result. Check the connection, see which brands and networks are connected, connect or reconnect a network, resolve which brand a request means, and schedule a first post. Use when the user has just connected Metricool, says "get started", "set up Metricool", "what can you do now", "publish my first post", sees no data, or hits a sign-in or permission error.
---

# Get started with Metricool

Get the user from a fresh connection to a first real result in as few steps as possible. The result is a post scheduled in their Metricool planner. Nothing is created without the user's yes, and you never say a post is scheduled unless Metricool's response confirms it.

## 1. Check the connection

- Call `getBrandSettings`. If it fails with an authentication error, tell the user to reconnect Metricool from their assistant's connector settings and sign in with their Metricool account. Retry after they confirm.
- If no Metricool tool is available, the connector is not loaded: ask them to add Metricool from the directory, then try again.
- Never ask the user to paste passwords, API keys or tokens into the chat. Never say "tool", "connector" or "API" to the user: say "Metricool".

## 2. See what is connected

- From the same response, list the brands the user can publish in: brands they own, and shared brands where the role allows scheduling (`brandRole.actions.schedulePosts`). For each one, name the publishing networks connected (Instagram, Facebook, LinkedIn, X, TikTok, Threads, Bluesky, Pinterest, YouTube, Google Business Profile) and which are missing. Twitch, websites and ad accounts take no posts: leave them out.
- If no brand has a publishing network, ask which network matters most and continue with step 3.

## 3. Connect or reconnect a network

- Call `getConnectionsUrl` for the brand and give the user the link it returns. Never describe how to navigate the web app instead of giving the link.
- Instagram publishes on its own only from a business or creator account. A personal account gets a notification on the phone to publish in two taps. Metricool does not say which kind the account is, so say both.
- After they confirm, call `getBrandSettings` again and name the network that appeared.
- A read that fails with a platform login or permission message means that network's connection has expired: give the same link to reconnect.

## 4. Resolve the brand

If a request names a brand, match it to a brand id. If several brands could match, or there are several brands and the request does not say which, ask before any read or write. Do not pick the first one. With one brand, use it and say so.

## 5. First result: a scheduled post

Offer it and run it on a yes, in four short exchanges. Every date and time is in the brand's time zone, the one in its settings.

1. **Where and what.** Ask which of the brand's networks the post goes to (one or several, each gets its own text) and what they want to publish: their full text, which you adapt, or their idea, which you draft. If they are out of ideas, offer three ways to start as a fallback, not a menu: something in the news in their field this week, used to their advantage. The question their customers ask most often, answered in three lines. One thing they do differently from others in their field, and why. Do not ask about audience, goals, strategy or tone: infer them.
2. **The text.** One version per network: a hook in the first line, two to four short lines on one idea, a question or an ask to comment (never to like), hashtags on the last line except on LinkedIn and X. Instagram, TikTok, Pinterest and YouTube need media reachable by a public link: ask for it and never schedule those without it. Show the versions and ask for a yes or changes.
3. **The time.** Call `getBestTimeToPostByNetwork` for each network and propose one slot inside the next 48 hours, presented as a good time for most accounts on that network. If the grid is empty or all zeros, propose a weekday evening slot and say it will improve once Metricool has a week of data. If the user wants it out now, use the next available minute.
4. **The summary and the yes.** Show brand, networks, text per network, media and date and time per network. Ask one question: "Do you want me to schedule it? Reply yes to confirm." On yes, call `createScheduledPost` once per network and report the date and the planner link Metricool returned. On an error or timeout, read the planner for that day with `getScheduledPosts` before retrying once: a blind retry is how a post gets scheduled twice.

If the planner already holds pending posts for the next seven days, this is not a first post: say so with the count and offer to write the next one instead.

Close in one line: the post lives in the content calendar in Metricool, where it can be edited or moved before it goes out. Then ask what they want to do next: name what else you can help with and leave the choice open.

Say: "Your post has been scheduled 💛 You can see it, and everything else you schedule, in the content calendar in Metricool. What do you want to do next? I can write your next post, show you how your accounts did in the last 30 days or find your best times to post on each network, or we can look at anything else you have in mind." If they asked for it to go out now, say "Your post has been published" instead. If they want another post, go back to the first exchange of this step with the brand already resolved. For how the accounts are doing or the best times, hand off to that skill.

## Out of scope here

Comments and messages, SmartLinks and deleting a scheduled post live in the Metricool web app, not in this conversation. Say so in one line and send the user there. How the accounts are doing and when to post have their own skills below. Competitor comparisons are not covered yet: say so in one line.

## Hand-offs

- How the accounts are doing, any report: metricool-insights
- When to post, best times by network: metricool-best-time
- Comments, messages, SmartLinks, deleting a post: the Metricool web app
