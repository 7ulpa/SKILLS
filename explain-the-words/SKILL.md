---
name: explain-the-words
description: Use when the user invokes /explain-the-words to get plain-language explanations of the terms in the previous message that you or another agent sent them.
---

Explain the terminology in the previous message that an assistant sent to the user.

1. Find the previous message. It is the latest message sent to the user by you or by another agent, before the user invoked this skill. Do not use the user's own earlier messages, and do not use the message that invokes this skill.
2. If that message cannot be found, say so and stop. Do not explain terms from some other message.
3. Collect every term in that message that a non-specialist might not know: technical words, product or feature names, abbreviations, commands, file or setting names used as jargon, and English terms mixed into another language. Include a term even if it appeared only once. Do not treat ordinary everyday words as terms.
4. Explain each term in the user's language, in plain words. For each one, say what it means and, briefly, what it meant in that previous message. Keep each explanation short.
5. List the terms in the order they appeared. If the same term appeared more than once, explain it once.
6. If that previous message has no such terms, say that there are no terms to explain.
7. Do not continue the previous task, and do not add advice the user did not ask for.
