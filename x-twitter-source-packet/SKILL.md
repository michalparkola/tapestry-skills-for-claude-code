---
name: x-twitter-source-packet
description: Collect public X/Twitter URLs, searches, replies, and user timelines into clean source packets for later learning or action planning. Use when the user provides an x.com or twitter.com URL, asks to archive tweets or replies, or wants X/Twitter evidence turned into a readable source file.
allowed-tools: Bash,Read,Write
---

# X/Twitter Source Packet

This skill turns public X/Twitter material into a clean source packet that can feed `learn-this`, `ship-learn-next`, research notes, or product planning.

Use TweetClaw only as an optional extraction helper when OpenClaw is available. Keep this skill focused on read-only source collection. Do not draft, schedule, publish, DM, monitor, upload media, run giveaways, or create webhooks from this skill.

## When to Use This Skill

Activate when the user:
- Provides an `x.com` or `twitter.com` URL
- Asks to collect tweets, replies, quote context, or a public timeline
- Wants public X/Twitter discussion turned into notes or an action plan
- Needs source evidence before writing, planning, or deciding

## Output

Create one Markdown file named from the topic or URL, for example:

```text
X Source Packet - Product Launch Feedback.md
```

Use this structure:

```markdown
# X Source Packet - Topic

Source: <URL or query>
Collected: <ISO date>
Scope: public tweets, replies, and user context only

## Summary
- 3-5 bullets on what the source material says.

## Notable Posts
| Author | URL | Date | Why It Matters |
|---|---|---|---|

## Reply Themes
- Theme: evidence and representative URLs.

## Open Questions
- What still needs verification?

## Next Use
- Suggested `ship-learn-next` quest or research follow-up.
```

## Collection Paths

### Path A: OpenClaw + TweetClaw Available

Check whether OpenClaw and TweetClaw are available:

```bash
command -v openclaw
openclaw plugins inspect tweetclaw --runtime --json
```

If TweetClaw is missing and the user wants OpenClaw-backed extraction, install the official npm package:

```bash
openclaw plugins install npm:@xquik/tweetclaw
openclaw config set tools.alsoAllow '["explore", "tweetclaw"]'
openclaw plugins inspect tweetclaw --runtime --json
```

Then use the OpenClaw `explore` tool first to identify the smallest read-only endpoint for the task, and use `tweetclaw` only for that endpoint.

Good read-only fits:
- Search tweets for a query or hashtag
- Search tweet replies for a specific conversation
- Read a public user's recent tweets
- Look up public user context
- Export public follower context when the user explicitly asks for it
- Download media metadata when it supports the source packet

Do not use this skill for:
- Posting tweets or replies
- Direct messages
- Profile updates
- Monitors, webhooks, extraction jobs, or recurring work
- Giveaways or paid/private account actions

## Path B: TweetClaw Not Available

If OpenClaw or TweetClaw is not available:
1. Ask the user to provide exported text, screenshots, or a public archive link.
2. If the URL is publicly readable, try the article extractor only for visible page text.
3. Clearly mark missing replies, deleted posts, login-only content, or rate-limited material as gaps.

Never ask the user to paste API keys, cookies, passwords, signing keys, or raw account material into chat.

## Source Hygiene

- Keep URLs beside every claim.
- Separate direct quotes from summaries.
- Do not infer sentiment from a single post.
- Preserve uncertainty when replies are missing.
- Avoid scraping private, locked, deleted, or login-only content.
- Treat X/Twitter posts as leads, not verified facts.

## Hand Off to Ship-Learn-Next

After saving the source packet, ask:

```text
Do you want this turned into a Ship-Learn-Next action plan?
```

If yes, pass the saved Markdown file to `ship-learn-next` and create a concrete 5-rep plan from the collected evidence.
