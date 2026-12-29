# DAY 62: FRIDAY - Slack & Telegram Bots
**Week:** 9 — Real-World Tools (Part 1)  |  **Time:** 2-3 hours  |  **Difficulty:** Intermediate

## 🎯 What You'll Learn
- How to receive and respond to messages from a Slack app and a Telegram bot
- How to route slash-commands/bot-commands to different logic branches
- How to generate AI-powered responses instead of hardcoded replies
- How to log every bot interaction for later reporting

## 🎥 Watch First
No dedicated video link is provided for this lesson in the course materials — treat this as a hands-on build day, and cross-reference the [n8n Beginner Course (1/9)](https://www.youtube.com/watch?v=4BVTkqbn_tY) if you need a refresher on webhook trigger basics before starting.

## 🛠️ Build It: Step-by-Step
1. Create a Slack app at api.slack.com, add bot permissions (`chat:write`, `channels:read`, `channels:history`), install it to a workspace, and connect it in n8n (reuse your Day 58 credential if already set up).
2. Build a workflow with a Webhook trigger (Respond: "Using Respond to Webhook Node") that receives Slack events. Add an IF node: when `{{ $json.body.type }}` is `url_verification`, answer with a **Respond to Webhook** node returning the text `{{ $json.body.challenge }}`; otherwise answer straight away with an empty response, because Slack sends the event again if it waits more than 3 seconds. Publish it, then in your Slack app open **Event Subscriptions**, paste the production URL, and subscribe to the `message.channels` bot event. After the empty response, add an IF that continues only when `{{ $json.body.event?.bot_id }}` is empty, so the bot never answers itself. Then the workflow extracts `user_id`, `channel_id`, and `message_text`, and sends the text to an OpenAI node to determine intent.
3. Add a second OpenAI node (or extend the first) to generate a friendly, on-brand response, then send it back via the **Slack** node's "Post Message" operation, threaded to the original message.
4. Create a Telegram bot via BotFather, get its token, and connect it in n8n as a Telegram credential.
5. Build a Telegram workflow that checks whether an incoming message starts with `/` (a command) using an IF node, and routes `/start`, `/help`, and `/report` to different response branches with a Switch node.
6. Implement the `/report` command to call an OpenAI node that generates a short status summary, then sends it back via the Telegram node.
7. Log every bot interaction (platform, user, message, response) to an Airtable table so you have a record for client reporting later.
8. Test both bots with real messages, including at least one command and one free-text question, and confirm responses arrive within a few seconds.

## 🔑 Credentials Needed
- Slack credential (from Day 58, or newly created bot-scoped app)
- Telegram bot token (new — create via BotFather)
- OpenAI credential (from Day 58)
- Airtable credential (from Day 58)

## ✅ Definition of Done
- [ ] A Slack bot that responds to a real message in a channel with an AI-generated reply
- [ ] A Telegram bot that responds correctly to `/start`, `/help`, and at least one free-text message
- [ ] Every interaction (both platforms) is logged to Airtable with user, message, and response
- [ ] You tested both bots live, not just by executing the workflow manually with sample JSON

## 🐛 Common Pitfalls
- Slack won't save your webhook address until the workflow returns the `challenge` it sends (step 2), so publish the workflow before you paste the URL
- A bot that doesn't skip its own messages replies to its own replies without end, and each one costs an AI call
- Telegram commands are case-sensitive and must match exactly (`/Start` ≠ `/start`) — normalize input text before routing
- Sending AI responses with no length limit can exceed Slack/Telegram message size limits or feel overwhelming to the user — cap response length in your prompt

## 🏭 Industry Track Application
Client-facing bots are a common productized deliverable. A logistics track might build a Telegram bot that gives drivers/dispatchers real-time delivery status on request; a fintech track might build a Slack bot for internal fraud-alert triage; a marketing track might build a bot that answers common client FAQ via Slack. Design today's `/report` command around a report your industry's clients would actually ask for.
