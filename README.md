# Inbox triage

A skills-only Rakazo plugin. It has your bot watch your inbox and chats, tell you at once when something needs you, and stay quiet about everything else. Your morning and evening reports then recap all of it, so you can trust nothing slipped through.

## What you get

- **`inbox-triage` skill**: sorts new messages into five tiers (broadcast, always notify, ignore, recap, no match → notify). It sends a single short message per run for the items that need you and nothing otherwise.
- **`inbox-recap` skill**: writes the inbox section of a report. Important items get one line each, marked as notified or still open. Everything else is summed up in a sentence or two. When a message was sorted wrongly, it suggests a rule change for you to approve.
- **`/inbox-triage-setup` command**: asks which sources to watch and what matters to you. It saves your rules to the bot's memory and creates the watch and report routines.

## Why it is built this way

- **Notify once, recap later.** A message that needs you should not wait for a report, and a newsletter should not interrupt you. Reports are for a complete second look.
- **Mass mail is its own tier.** Schools and companies send "exam" and "deadline" to everyone. Checking broadcast senders first stops those from interrupting you.
- **Unknown senders count as important.** A stranger is safer to mention than to miss. Teach the bot to quiet them as you go.
- **Cheap to run.** The watch uses Rakazo's "when something changes" trigger, so the model runs only when there is new mail. It reads just enough of each message to decide and sends one message per run. Recap items are only read when the report runs. A smaller model is plenty for the watch.
- **Rules change only with you.** The recap suggests rule fixes; the bot updates its rules only after you agree.

## Install

1. In Rakazo, open **Integrations** → **+** → **From GitHub**.
2. Paste this repository's URL, choose **Preview**, then **Add skills**.
3. In a chat with your bot, run `/inbox-triage-setup`.

You need at least one inbox the bot can read through its tools. That can be a connected email account, Slack or Teams, or mail forwarded to the bot's own address. The plugin adds no tools of its own and runs no code.

## Customise

The rules live in one memory called "Inbox triage rules". Tell the bot "add billing@example.com to always notify" or "stop telling me about webinar invites", or edit the memory directly. See [examples/triage-rules.example.md](examples/triage-rules.example.md).

## License

Apache-2.0
