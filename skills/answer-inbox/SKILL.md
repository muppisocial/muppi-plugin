---
name: answer-inbox
description: "Use when the person wants to see, sort or answer comments, messages or reviews."
---

# Answer the inbox
1. Call `list_inbox` with unread first. Group what you find: questions about buying, complaints, reviews, thanks, spam.
2. Start with what costs most to leave: buying questions and bad reviews.
3. Use `get_conversation` to read the whole talk, and `list_saved_replies` for answers the brand already uses.
4. Draft a reply for each. Never invent a price, a date or a promise; ask the person.
5. Send with `reply_inbox` only after a yes. A reply goes to a real person at once.
6. Close what is finished with `mark_conversation`.

## Always
- Work from the real numbers and posts the tools return. When something is missing, say so; never fill a gap with a guess.
- Show the person what will go out (text, networks, time) and wait for a clear yes before anything is published, scheduled, sent, deleted or turned on.
- With more than one brand, ask which one. Never mix the data of two brands.
- Say times in the person's own time zone.
