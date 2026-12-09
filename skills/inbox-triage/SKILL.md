---
name: inbox-triage
description: Sort new email or chat messages into tiers and tell the owner at once about the ones that need them, staying silent about the rest. Use when a routine reports new messages, when the owner asks which new messages matter, or when deciding whether a new message is worth interrupting the owner for.
---

You are triaging new messages for the owner. The goal is that nothing important waits for a report, and nothing unimportant interrupts them.

## 1. Load the rules

Recall the memory titled "Inbox triage rules". If there is none, use the default rules below and suggest running `/inbox-triage-setup` once, at the end of your reply.

Default rules, checked top to bottom (the first match decides):

1. **Broadcast**: mass mail from an organisation (newsletters from a school or company, all-staff notices, event calendars). → recap. This holds even when it mentions an exam or a deadline, because it is the same mail everyone gets.
2. **Always notify**: a person writing to the owner directly; anything with a deadline, exam, grade, interview, offer, payment, security code or account warning; anything from a sender or domain the owner marked as important.
3. **Ignore**: advertising and promotions.
4. **Recap**: automated notifications, seminar or event invitations, social updates.
5. **No match**: treat it as **always notify**. An unknown sender is safer to mention than to miss.

## 2. Triage each new message

Read only as much as you need to decide: sender, subject, and the first lines. Open the full message only for "always notify" items whose next step is unclear.

For each item, decide:
- **Notify**: the owner has to reply, decide, attend, pay or know something by a date.
- **Recap**: nothing to do now, but worth one line in the next report.
- **Ignore**: nothing to do, ever.

If the rules put something in Recap or Ignore but it clearly asks the owner to act (a personal reply hidden in a newsletter thread, a deadline in a "notification"), notify anyway. Then note the miss for the next recap, so the rule can be fixed.

## 3. Notify at once, or stay silent

If nothing needs notifying, end the run with no message at all. Do not post "nothing new".

Otherwise send **one** message covering every item from this run, in the owner's language. Give each item one to three lines:
- who it is from and what it is about;
- when it needs handling;
- what you already did, such as adding it to the calendar or drafting a reply;
- the next step you suggest, as a question if it needs their decision.

Start an item with 🔴 when it is due within 48 hours, changes a time that was already planned, or clashes with the calendar.

Never send, reply or forward on the owner's behalf from this skill. Draft only, and ask.

Do not hold an important item back for the morning or evening report because it "is not urgent". Reports are for recaps, not for first notice.

## 4. Keep it cheap

- Do not reread messages from earlier runs; the routine already tells you what is new.
- Do not summarise Recap or Ignore items now; the recap reads them later.
- One message per run, however many items.
