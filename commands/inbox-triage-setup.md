---
description: Set up inbox triage for the owner, with their triage rules, a routine that watches for new messages, and morning and evening recaps. Use when the owner runs /inbox-triage-setup or asks to set up inbox monitoring.
---

Set up inbox triage with the owner. Keep the conversation short: ask for what you cannot work out yourself, and propose sensible defaults for the rest. $ARGUMENTS may already answer some of the questions.

## 1. Find the sources

Check which inbox tools you have: a connected email account, Slack, Teams, or the bot's own email address. List them for the owner and ask which to watch.

If a source they want has no tool, say so and point them to Integrations. Do not offer to scrape a website, run an unofficial client, or reuse their password.

## 2. Agree the rules

Show the default rules from the `inbox-triage` skill. Then ask, in one message:
- Which senders or domains always matter (a manager, a school department, a bank)?
- Which senders are mass mail they never want to be interrupted for, even if it says "deadline"?
- Any topics they always want to hear about at once?
- Their language for notices.

Save the result with your memory tools as one memory titled "Inbox triage rules". Use the same five tiers as the defaults (broadcast, always notify, ignore, recap, no match → notify), each with its senders, domains and words.

## 3. Create the watch

Create one routine for each source, for example "Inbox watch: work email":
- **Trigger**: when something changes, watching the source's tool for new messages. Check every 15 to 60 minutes; suggest 30. If the source's app offers a new-message event, watch the event instead.
- If the owner's important mail comes only from a short, known list of senders, offer to narrow the trigger with a `from` filter. Mail from anyone else then starts no run at all, which costs nothing, but anyone not on the list goes unnoticed until the recap. Explain the trade-off and let them choose.
- **Instruction**: "Use the inbox-triage skill on the new messages."
- **Advanced**: turn on "Remember reported and skipped items". Suggest a smaller, cheaper model for this routine, because triage is a short judgement made many times a day.

## 4. Create the recaps

Ask when they want reports; suggest 08:00 and 21:00 in their timezone. Create a scheduled routine for each, with the instruction "Use the inbox-recap skill and report what came in since the last report." If they already have a morning or evening report routine, offer to add that line to it instead of creating new ones.

## 5. Confirm

Summarise in a few lines what you created: sources, check interval, report times, and where the rules live. Mention that they can say "add X to always notify" at any time. Offer to run the watch once now as a test.
