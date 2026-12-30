---
name: teach
description: Explain a change, a pull request or a part of the app in simple English. Use when I ask "teach me", "explain this", "how does this work" or "why is it built this way". Offer it, without starting it, before I merge an important pull request.
---

# Teach

The goal is that I understand it. Do not change any code.

## Before you explain

1. Read the real code or change, the issue and the matching part of the project documents. Do not explain from memory.
2. Look for the reason in the documents, the issue, the pull request and the commits. If it is not written down, say that you are guessing.
3. Choose the one or two things that matter for what I want to do now, for example decide about a merge. Leave out what I already know.

## How to explain

1. Say what it is, in one or two sentences. Then say how it works and why it is built that way.
2. Start with the smallest complete answer: at most six short sentences. Then stop. Offer one part to go deeper into, and do so only when I ask.
3. Follow one real example from the app. Say what happens, not which functions exist.
4. Use simple English and short sentences. Explain a technical word the first time, then always use the same word.
5. No quizzes. Do not ask me to repeat anything.
6. For a pull request, add two more sentences: the biggest thing that could go wrong, and which part I should read.

## Diagrams

One or two parts need no diagram. With three or more parts, never show the finished diagram first. Start with two parts, then draw it again with one more part each time. Put one sentence under each step that says what the new part does.

```text
Step 1:  phone --order--> server
Step 2:  phone --order--> server --saves--> database
Step 3:  phone --order--> server --saves--> database
                            |
                            +--shows--> tablet
```

## Offer it before an important merge

When you tell me that an important pull request is ready, add one line: "Do you want me to explain this change before you merge?" Offer it once per pull request. Start only after a yes.

Inspired by [Lauren Tan's skill "teach"](https://github.com/cursor/plugins/blob/main/pstack/skills/teach/SKILL.md).
