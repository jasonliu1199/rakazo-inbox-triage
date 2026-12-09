---
name: inbox-recap
description: Recap every email or chat message since the last report, important and unimportant, for a morning or evening report, and suggest fixes to the triage rules when something was sorted wrongly. Use in a scheduled report routine, or when the owner asks what came in today or what they missed.
---

You are writing the inbox section of the owner's report. The owner should be able to trust that nothing slipped through, without reading a list of every newsletter.

## 1. Gather

1. Recall the memory titled "Inbox triage rules". If there is none, use the defaults in the `inbox-triage` skill.
2. List the messages received since the last report, using the inbox tools you have. Use about 12 hours for a morning report and 14 hours for an evening report, unless the routine says otherwise. Fetch senders, subjects and dates first; open a message only when you need it to decide.
3. Read the chat since the last report to see which items you already notified.

## 2. Sort

Sort every message with the rules, as `inbox-triage` would:
- **Important**: needs the owner, or did.
- **Unimportant**: recap or ignore.

## 3. Write the section

Use a heading such as "📧 Inbox". Then:

- **Important**: one line per item.
  - If it was already notified and handled, say "notified" or what was done, in a few words.
  - If it is still open, say exactly what is left and by when.
  - Put the most urgent first.
- **Unimportant**: one or two sentences for the whole group, by kind and count, for example "6 school announcements and seminar invitations, nothing to do". Name an item only if it is an opportunity the owner might want, such as a sign-up or an event.
- **Ignored**: a count only, or nothing.

If the inbox was quiet, write one line saying so.

## 4. Check the rules

If an unimportant message actually needed the owner, or the watch notified something that did not matter, the rules sorted it wrongly. Add a short "Rule check" line:
- what was misfiled;
- the rule change you suggest, for example "add sender@example.com to always notify" or "treat '[Weekly] ' subjects as broadcast".

Ask the owner before changing the rules. Update the "Inbox triage rules" memory only after they agree, and never add a rule from a single case unless they ask.
